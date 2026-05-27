# Resources, Prompts, and Subscriptions

> **⚠️ Pending v2.0.0 review.** This page was last refreshed for v1.0. The 3 MCP resources (`zim://files`, `zim://{name}`, `zim://{name}/entry/{path}`) and 3 slash-command prompts (`/research`, `/summarize`, `/explore`) are unchanged in v2.0.0, but their internal workflow uses the v2 8-tool surface (e.g. `/research` now uses `zim_search(cross_file=True)` + `zim_get(view="summary")`). For current canonical tool reference see the [API Reference](API-Reference) and the [v1 → v2 migration table](https://github.com/cameronrye/openzim-mcp/blob/main/CHANGELOG.md#migrating-from-v1x--v2-beta).

OpenZIM MCP exposes three MCP "resources", three slash-command "prompts", and a polling-based subscription system for live update notifications. This page is the canonical reference for each.

> **Source of truth:** [openzim_mcp/tools/resource_tools.py](https://github.com/cameronrye/openzim-mcp/blob/main/openzim_mcp/tools/resource_tools.py), [openzim_mcp/tools/prompts.py](https://github.com/cameronrye/openzim-mcp/blob/main/openzim_mcp/tools/prompts.py), [openzim_mcp/subscriptions.py](https://github.com/cameronrye/openzim-mcp/blob/main/openzim_mcp/subscriptions.py).

These are all **always available** regardless of mode (Simple or Advanced).

---

# Resources

MCP resources are URI-addressable data. Clients with a resource browser or `@`-mention picker (Claude Code, Inspector) surface them automatically.

## `zim://files`

JSON list of every ZIM file in the allowed directories.

```json
[
  {
    "name": "wikipedia_en_100_2025-08.zim",
    "path": "/srv/zim/wikipedia_en_100_2025-08.zim",
    "size": 124857600,
    "modified": "2025-08-15T10:30:00"
  }
]
```

Same shape as `list_zim_files` tool output.

## `zim://{name}`

Overview of one ZIM file. `{name}` is the bare basename without `.zim` (e.g. `wikipedia_en_100_2025-08`). Returns metadata, namespace summary, and a main-page preview (truncated to 2000 chars).

```json
{
  "name": "wikipedia_en_100_2025-08",
  "path": "/srv/zim/wikipedia_en_100_2025-08.zim",
  "metadata": {
    "Title": "Wikipedia",
    "Language": "eng",
    "Creator": "Wikipedia",
    "Flavour": "maxi",
    ...
  },
  "namespaces": { ... },
  "main_page_preview": "..."
}
```

If a section fails to load (rare — corrupt archive, missing metadata), it's reported in `metadata_error` / `namespaces_error` / `main_page_error` rather than aborting the whole response.

## `zim://{name}/entry/{path}` *(new in v1.0)*

Single entry served with native MIME type. The MIME type is detected from libzim's `Item.mimetype` and reported back per request — text entries return text bodies; binary entries (images, PDFs, audio) return raw bytes (FastMCP base64-wraps).

### URL encoding requirement

**Clients MUST URL-encode `/` as `%2F`** in the `{path}` segment. FastMCP's URI template engine treats `/` as a segment separator, so a literal slash won't route. Other RFC 3986 reserved characters in the path also need encoding (e.g. `?` as `%3F`).

```
zim://wikipedia_en/entry/A%2FClimate_change
zim://wikipedia_en/entry/I%2FFlag_of_France.svg
```

Without the encoding, the resource fetch returns a "not found" error even when the entry exists.

### MIME type behavior

- HTML / text → `text/html`, `text/plain`, `application/json`, `application/xml`, `application/javascript` returned as decoded text.
- Binary (anything else) → returned as raw bytes; FastMCP base64-wraps them on the wire.
- Unknown / missing MIME → `application/octet-stream`.

Charset parameters (`text/html; charset=utf-8`) are stripped before reporting; only the bare MIME type ends up in the response.

### When to use this vs `get_zim_entry`

| Concern | Per-entry resource | `get_zim_entry` tool |
|---------|---------------------|----------------------|
| Direct browser/MCP-client rendering (HTML, image, PDF) | preferred | not designed for this |
| Native MIME type | yes | wraps in markdown |
| Smart-retrieval fallback | no — direct path only, must know exact path | yes — search-derived term fallback |
| Truncation / `max_content_length` | no | yes |
| Binary content with metadata wrapping | bare bytes only | use `get_binary_entry` for metadata |

For LLM workflows that need processed text + smart fallback, prefer the tool. For "render this entry" workflows, prefer the resource.

---

# Prompts

MCP prompts are pre-built workflows clients can invoke as slash commands. Each one returns a list of messages instructing the LLM to chain a specific multi-step ZIM operation.

> **Hardening:** user-supplied arguments are sanitized before interpolation — control characters replaced with spaces, backticks stripped (template delimiter), length capped at 200 characters. Apostrophes and double quotes are *preserved* (real entry paths contain them, e.g. `C/Schrödinger's_cat`). If args reduce to empty after sanitization, the prompt body asks the user to re-supply them.

## `/research`

```python
research(topic: str)
```

Searches across every ZIM file for a topic, then drills into the top hits. Workflow:

1. `search_all(query=topic)` to find which ZIM files have relevant content
2. `get_entry_summary` on the top 3 hits across files for concise overviews
3. Identify sub-topics worth exploring; ask the user which to pursue

Use case: "I want to research X but I don't know which archive has the best material."

## `/summarize`

```python
summarize(zim_file_path: str, entry_path: str)
```

Three-part article summary. Workflow:

1. `get_table_of_contents(zim_file_path, entry_path)` for structural overview
2. `get_entry_summary(zim_file_path, entry_path)` for the lead-paragraph summary
3. `extract_article_links(zim_file_path, entry_path)` for the most-mentioned related entries

Combined into: (a) one-paragraph TL;DR, (b) section list, (c) 5-10 most relevant outbound links.

## `/explore`

```python
explore(zim_file_path: str)
```

High-level briefing of one ZIM file. Workflow:

1. `get_zim_metadata(zim_file_path)` — title, language, creator, flavour
2. `list_namespaces(zim_file_path)` — namespace breakdown, noting minority namespaces (M, W, X)
3. `get_main_page(zim_file_path)` — the entry point
4. `walk_namespace(zim_file_path, "C", limit=5)` — sample article content

Produces a compact briefing of what the archive is, what it covers, and what typical content looks like.

## When to use prompts vs raw tool calls

If your client supports MCP prompts, prefer them — they save the LLM from having to remember the orchestration. If you're building your own client or your host doesn't surface prompts, the same workflows are easy to call directly with the underlying tools.

---

# Subscriptions

OpenZIM MCP supports the MCP `resources/subscribe` and `resources/unsubscribe` requests on `zim://files` and `zim://{name}`. The server emits `notifications/resources/updated` whenever:

- A `.zim` file is added to or removed from an allowed directory (subscription target: `zim://files`)
- A specific `.zim` file's mtime changes (subscription target: `zim://{name}`)

Detection is **mtime-based** — same-size archive replacement (which is common when re-downloading from Kiwix) is detected via the mtime change.

## Configuration

| Env var | Default | Range | Notes |
|---------|---------|-------|-------|
| `OPENZIM_MCP_SUBSCRIPTIONS_ENABLED` | `true` | bool | master switch — `false` skips the watcher entirely; subscribe calls succeed but never fire updates |
| `OPENZIM_MCP_WATCH_INTERVAL_SECONDS` | `5` | 1-60 | polling interval; the watcher rescans allowed directories on this cadence |

For production HTTP services with low-priority watching, increase to `15-30s` to reduce I/O churn. For interactive desktop use, the default is fine.

## Lifespan integration

Under the streamable-HTTP transport the watcher is started/stopped via a lifespan-context wrapper around FastMCP's own lifespan handler. (FastMCP supplies a custom lifespan, so `add_event_handler('startup', …)` is silently a no-op — the wrapper is the only path that works.)

## Subscriber behavior

- The fan-out is concurrent (`asyncio.gather`); one slow subscriber doesn't delay the others.
- Per-subscriber send timeout is 5 seconds (`TIMEOUTS.SUBSCRIPTION_SEND_SECONDS`); a subscriber that doesn't respond is treated as dead and evicted from the registry.
- `asyncio.CancelledError` from a subscriber is re-raised, not swallowed — clean shutdown propagates correctly.

## Client example (pseudocode)

```python
# After the initial MCP handshake:
await session.subscribe_resource("zim://files")

async for notification in session.notifications():
    if notification.method == "notifications/resources/updated":
        uri = notification.params["uri"]
        # Refresh your local view of the resource
        new_state = await session.read_resource(uri)
```

Specifics depend on your MCP client SDK — check its subscription API.

## Implementation note

Resource handler registration uses a private FastMCP attribute (`_mcp_server`) — see `docs/superpowers/notes/2026-05-01-subscription-api-spike.md` in the repo for the SDK-behaviour analysis. This is fragile if FastMCP changes its internals; the spike notes track that risk.

---

**API Reference for tools:** [API Reference](API-Reference). **HTTP transport details:** [HTTP and Docker Deployment](HTTP-and-Docker-Deployment). **Configuration knobs:** [Configuration Guide](Configuration-Guide).
