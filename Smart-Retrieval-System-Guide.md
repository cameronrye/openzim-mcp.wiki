# Smart Retrieval System Guide

> **⚠️ Pending v2.0.0 review.** This page was last refreshed for v1.0 and may reference the legacy 22-tool advanced surface (e.g. `get_zim_entry`, `find_entry_by_title`). v2.0.0 consolidated this to 8 tools — the smart-retrieval fallback now lives inside `zim_get(entry_path=...)` (single-entry mode) and uses `zim_search(mode="title")` as its title-lookup fallback. The underlying resolution algorithm is unchanged. For current canonical tool reference see the [API Reference](API-Reference) and the [v1 → v2 migration table](https://github.com/cameronrye/openzim-mcp/blob/main/CHANGELOG.md#migrating-from-v1x--v2-beta).

How OpenZIM MCP resolves entry paths when direct access fails — and how to debug it when it doesn't.

> **Source of truth:** [openzim_mcp/zim/content.py](https://github.com/cameronrye/openzim-mcp/blob/main/openzim_mcp/zim/content.py) (`_get_entry_content`) and [openzim_mcp/zim/search.py](https://github.com/cameronrye/openzim-mcp/blob/main/openzim_mcp/zim/search.py) (`_extract_search_terms_from_path`, `_find_entry_by_search`).

## What it is

ZIM entry paths aren't always predictable. Wikipedia's "Photosynthesis" might live at `A/Photosynthesis`, `C/Photosynthesis`, `Photosynthesis`, or under a slug variant. Smart retrieval is the fallback path that turns "I have a guess at the path" into "here's the article" without forcing the LLM to do trial-and-error.

It applies to **every entry-resolving tool**, not just `get_zim_entry`:

- `get_zim_entry`
- `get_binary_entry`
- `get_article_structure`
- `extract_article_links`
- `get_table_of_contents`
- `get_entry_summary`
- `get_related_articles` (resolves the source entry before extracting links)

These all share `_resolve_entry_with_fallback` in `zim/structure.py`.

## How it works

The `_get_entry_content` flow is four steps. There is no scoring, no confidence value, no "pattern learning" — just direct → search-derived terms → cache the resolved path.

```
1. Cache check
   ─────────────
   Look up `path_mapping:{archive}:{requested_path}` in the global cache.
   If present, try the cached resolved path directly. If the cached lookup
   fails (cached path now stale), drop the cache entry and continue.

2. Direct access
   ──────────────
   Try `archive.get_entry_by_path(requested_path)`. Follow redirect chains
   up to MAX_REDIRECT_DEPTH (10) — cycles raise OpenZimMcpArchiveError and
   propagate (we do not search for cycles).

3. Search-derived term retrieval
   ─────────────────────────────
   Generate candidate search terms via `_extract_search_terms_from_path`:
     - the path with the leading namespace stripped (`A/Photosynthesis` → `Photosynthesis`)
     - the full path string
     - underscore ↔ space variants
     - URL-decoded variant
   Query libzim's Searcher with each term in order. The first result that
   passes `_is_path_match` wins. (No fuzzy matching, no scoring.)

4. Cache the resolved path
   ───────────────────────
   On success, write `cache.set("path_mapping:{archive}:{requested}", resolved)`.
   The TTL is the global cache TTL — there is no per-entry TTL or
   confidence-tiered expiration.
```

The `resolved` path stored in the cache may differ from both the requested path *and* the path that initially matched in step 3, if redirect-following took us further. Subsequent requests for the same `requested_path` skip the redirect chain entirely.

## Cache structure

The smart-retrieval cache shares the global `OpenZimMcpCache` (LRU + TTL). Path-mapping entries use the key prefix `path_mapping:` and store the resolved path string as the value:

```
key:   "path_mapping:/srv/zim/wikipedia.zim:A/Photosynthesis"
value: "C/Photosynthesis"
```

The archive path is part of the key so identical entry names in different ZIM files don't collide. There is no separate `OPENZIM_MCP_SMART_RETRIEVAL__*` config namespace — tune via the global `OPENZIM_MCP_CACHE__*` settings (see [Configuration Guide → Cache](Configuration-Guide#cache)).

## What you see in the response

When direct access succeeds, `get_zim_entry` returns:

```
Title: Photosynthesis
Path: C/Photosynthesis
Type: text/html

## Content
...
```

When smart-retrieval fallback resolves to a different path, the response shows both:

```
Title: Photosynthesis
Requested Path: A/Photosynthesis
Actual Path: C/Photosynthesis
Type: text/html

## Content
...
```

Use this to check whether your guessed paths are accurate or you're relying on the fallback.

## Errors that bypass fallback

Some failures are *not* candidates for search-based retrieval — searching would either return the same broken path or a misleading match. These propagate unchanged:

- **Redirect cycles** — `OpenZimMcpArchiveError: Redirect cycle detected`
- **Redirect chain exceeded `MAX_REDIRECT_DEPTH=10`** — `OpenZimMcpArchiveError: Maximum redirect depth exceeded`
- **Transient libzim content errors** — these do not poison the cache (failed reads do not write to the path-mapping cache, v1.0 fix)

If you see a redirect-cycle error, the ZIM file's data is broken; smart retrieval cannot fix it.

## Tuning

There are no smart-retrieval-specific knobs. The global cache config governs:

| Setting | Effect on smart retrieval |
|---------|---------------------------|
| `OPENZIM_MCP_CACHE__ENABLED=false` | No path-mapping cache; every fallback re-runs the search loop |
| `OPENZIM_MCP_CACHE__MAX_SIZE` | LRU evicts older mappings when full |
| `OPENZIM_MCP_CACHE__TTL_SECONDS` | Mapped path expires after TTL; next request re-resolves |
| `OPENZIM_MCP_CACHE__PERSISTENCE_ENABLED` | Path mappings survive restart when on |

For workloads that hit the same articles repeatedly, increase `MAX_SIZE` and `TTL_SECONDS`. For low-memory deployments, decrease both.

## Diagnostics

There is no `smart_retrieval` block in `get_server_health` — smart-retrieval activity shows up as cache hits/misses in `cache_performance`. To see the actual mapping decisions, run with `OPENZIM_MCP_LOGGING__LEVEL=DEBUG`:

```
DEBUG  Attempting direct entry access: A/Photosynthesis
DEBUG  Direct entry access failed for A/Photosynthesis: ...
INFO   Falling back to search-based retrieval for: A/Photosynthesis
INFO   Smart retrieval successful: A/Photosynthesis -> C/Photosynthesis
```

When something resolves "wrong":

1. Get the right path with `find_entry_by_title(zim_file_path, "Photosynthesis")` — title-indexed lookup, doesn't go through smart retrieval.
2. Or browse the namespace: `browse_namespace(zim_file_path, "C", limit=20)`.
3. Restart the server to flush the cache (there's no `cache_clear` tool in v1.0).

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| "Entry not found" after a successful search | the search term derivation didn't match — try `find_entry_by_title` to get the canonical path | use `find_entry_by_title` first, then call entry tools with the resolved path |
| Stale article body returned | path-mapping cache pointing at old redirect target | restart the server; consider a shorter `OPENZIM_MCP_CACHE__TTL_SECONDS` |
| Repeated direct-access failures even though the path looks right | namespace mismatch (e.g. modern domain-scheme archive) | use `list_namespaces` to see the real namespace inventory |
| Redirect-cycle error | the ZIM data is broken; smart retrieval can't fix it | fall back to a different ZIM build, or report to the producer |
| Slow first-call performance, fast subsequent | cold cache; first call ran the full search-derivation loop | normal — pre-warm by calling key entries on startup if needed |

## Related

- [API Reference → `get_zim_entry`](API-Reference#get_zim_entry) — the `Requested Path` / `Actual Path` response shape
- [Configuration Guide → Cache](Configuration-Guide#cache) — the only knobs that affect smart retrieval
- [Performance Optimization Guide](Performance-Optimization-Guide) — cache tuning patterns
- [Architecture Overview → ZIM operations](Architecture-Overview#zim-operations-zim-package) — where the smart-retrieval code lives
