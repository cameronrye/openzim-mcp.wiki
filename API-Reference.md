# API Reference

OpenZIM MCP exposes three kinds of MCP surfaces:

| Surface | Count (advanced mode) | Default mode |
|---------|------------------------|---------------|
| **Tools** (callable functions) | 21 | only `zim_query` exposed in Simple mode |
| **Prompts** (slash-command workflows) | 3 | always available |
| **Resources** (URI-addressable data) | 3 templates + subscriptions | always available |

In **Simple mode** (the default since v0.6.0) only the `zim_query` natural-language tool is exposed. Pass `--mode advanced` (or set `OPENZIM_MCP_TOOL_MODE=advanced`) to expose all 21 specialized tools below.

> **Source of truth:** [openzim_mcp/tools/](https://github.com/cameronrye/openzim-mcp/tree/main/openzim_mcp/tools). If signatures here disagree with code, file an issue — code is canonical.

## Output format

All tools return a single string. The shape depends on the tool:

- **JSON-string responses** (most tools) — JSON encoded as a string. Parse with `json.loads()` on the client side.
- **Markdown-string responses** — `get_zim_entry`, `get_main_page` (rendered text with `Title:`, `Path:`, `Type:` lines, then `## Content`).
- **Errors** — markdown blocks beginning with `**Parameter Validation Error**` or `**Operation Failed**`. Errors do *not* throw — every tool catches and renders to a string. Absolute filesystem paths are redacted to `...filename.zim` so the canonical allowed-directory layout is never leaked.

## Simple mode

### `zim_query`

Single natural-language tool exposed by default. Routes to the underlying advanced tools via an intent parser.

**Signature:**

```python
zim_query(
    query: str,
    zim_file_path: Optional[str] = None,
    limit: Optional[int] = None,
    offset: int = 0,
    max_content_length: Optional[int] = None,
) -> str
```

| Parameter | Type | Default | Notes |
|-----------|------|---------|-------|
| `query` | string | (required) | Natural-language question or instruction |
| `zim_file_path` | string | `None` | Auto-selects when only one ZIM is in the allowed dirs |
| `limit` | int | `None` | Max results for search/browse intents |
| `offset` | int | `0` | Pagination offset |
| `max_content_length` | int | `None` | Max characters for retrieved articles |

**Intents recognized** (incomplete list):

- "list available ZIM files"
- "search for biology in wikipedia.zim"
- "get article Evolution"
- "show structure of Biology"
- "browse namespace C with limit 10"
- "search all files for python"
- "walk namespace M"
- "find article titled Photosynthesis"
- "articles related to Climate_Change"

**Returns:** intent-specific output; for searches a JSON list of results, for retrievals a rendered article.

---

# Advanced tools (21)

## File listing

### `list_zim_files`

```python
list_zim_files(name_filter: str = "") -> str
```

| Parameter | Type | Default | Notes |
|-----------|------|---------|-------|
| `name_filter` | string | `""` | Case-insensitive substring; only files whose filename contains it are returned. NEW in v1.0. |

**Returns:** JSON string `[{name, path, size, modified}, ...]`.

```json
[
  {
    "name": "wikipedia_en_100_2025-08.zim",
    "path": "...wikipedia_en_100_2025-08.zim",
    "size": 124857600,
    "modified": "2025-08-15T10:30:00"
  }
]
```

---

## Content retrieval

### `get_zim_entry`

```python
get_zim_entry(
    zim_file_path: str,
    entry_path: str,
    max_content_length: Optional[int] = None,
    content_offset: int = 0,
) -> str
```

| Parameter | Type | Default | Range | Notes |
|-----------|------|---------|-------|-------|
| `zim_file_path` | string | (required) | | |
| `entry_path` | string | (required) | | e.g. `A/Some_Article` or `C/Some_Article` |
| `max_content_length` | int | from config | min 100 | rejected below 100 |
| `content_offset` | int | `0` | ≥0 | NEW in v1.0; page through long articles without re-fetching the prefix |

**Smart retrieval:** if direct path access fails, the tool falls back to search-derived candidate terms; resolved paths are cached. When fallback resolves to a different path, the response shows both `Requested Path:` and `Actual Path:`.

**Returns:** markdown body — `Title:` / `Path:` (or `Requested Path:` + `Actual Path:` after smart fallback) / `Type:` / optional `Content Offset:` / `## Content` block.

### `get_zim_entries` *(new in v1.0)*

```python
get_zim_entries(
    entries: List[Any],          # list of strings OR list of {zim_file_path, entry_path}
    zim_file_path: Optional[str] = None,
    max_content_length: Optional[int] = None,
) -> str
```

| Parameter | Type | Default | Notes |
|-----------|------|---------|-------|
| `entries` | list[str] or list[dict] | (required) | up to **50** per batch |
| `zim_file_path` | string | `None` | default archive when `entries` are bare strings or dicts omit their own |
| `max_content_length` | int | from config | per-entry limit |

Two accepted shapes for `entries`:

```python
# Shape 1: bare strings + default archive
get_zim_entries(["A/Foo", "A/Bar"], zim_file_path="/path/x.zim")

# Shape 2: dicts (mix archives in one batch)
get_zim_entries([
    {"zim_file_path": "/path/x.zim", "entry_path": "A/Foo"},
    {"zim_file_path": "/path/y.zim", "entry_path": "A/Bar"},
])
```

**Returns:** JSON string `{"results": [...], "succeeded": N, "failed": N}`. Each result has `index` (input order), `success` bool, plus either `content` or `error`. Per-entry failures don't abort the batch.

**Rate limiting:** charged per-entry, not per batch — a 50-entry batch costs 50 slots. Prevents trivial bypass.

---

## Navigation

### `browse_namespace`

```python
browse_namespace(
    zim_file_path: str,
    namespace: str,
    limit: int = 50,
    offset: int = 0,
) -> str
```

| Parameter | Range | Notes |
|-----------|-------|-------|
| `namespace` | | `C`, `M`, `W`, `X`, `A`, `I` for legacy schemes; domain-style names for modern archives |
| `limit` | 1-200 | default 50 |
| `offset` | ≥0 | default 0 |

**Returns:** JSON list of entries. Sampled — for very large namespaces, may cap at 200 entries; use `walk_namespace` for exhaustive iteration.

### `walk_namespace`

```python
walk_namespace(
    zim_file_path: str,
    namespace: str,
    cursor: int = 0,
    limit: int = 200,
) -> str
```

| Parameter | Range | Notes |
|-----------|-------|-------|
| `cursor` | ≥0 | entry ID to resume from |
| `limit` | 1-500 | default 200 |

Deterministic cursor pagination by entry ID. Pair `next_cursor` with a follow-up call until `done: true`.

**Returns:** JSON `{entries, next_cursor, done}`.

### `search_with_filters`

```python
search_with_filters(
    zim_file_path: str,
    query: str,
    namespace: Optional[str] = None,
    content_type: Optional[str] = None,
    limit: Optional[int] = None,
    offset: int = 0,
) -> str
```

Search with optional namespace and MIME-type filters. `limit` 1-100 if given. Streaming-scan implementation (no internal hard cap on hits).

**Returns:** JSON list of matching results.

### `get_search_suggestions`

```python
get_search_suggestions(
    zim_file_path: str,
    partial_query: str,
    limit: int = 10,
) -> str
```

`limit` 1-50, default 10. Auto-complete suggestions for partial queries.

**Returns:** JSON list of suggestion strings.

---

## Metadata

### `get_zim_metadata`

```python
get_zim_metadata(zim_file_path: str) -> str
```

Reads the M-namespace metadata. Returns JSON with title, language, creator, flavour, etc.

### `get_main_page`

```python
get_main_page(zim_file_path: str) -> str
```

Returns the main page entry. Resolved from `archive.main_entry` (which often redirects out of W namespace), with W-namespace fallback. Truncated to ~5000 characters for display.

### `list_namespaces`

```python
list_namespaces(zim_file_path: str) -> str
```

Returns JSON namespace breakdown. Deterministically surfaces minority namespaces (M, W, X, I) that random sampling could miss.

---

## Article structure

### `get_article_structure`

```python
get_article_structure(zim_file_path: str, entry_path: str) -> str
```

Extracts headings, sections, and key metadata. ZIM builds with the `mini` or `nopic` flavour often strip sub-section headings — check the ZIM's flavour metadata if you expect rich structure.

### `extract_article_links`

```python
extract_article_links(zim_file_path: str, entry_path: str) -> str
```

Extracts internal and external links. Drops non-navigable schemes (`javascript:`, `mailto:`, `tel:`, `data:`, `blob:`, `vbscript:`).

### `get_entry_summary`

```python
get_entry_summary(
    zim_file_path: str,
    entry_path: str,
    max_words: int = 200,
) -> str
```

`max_words` 1-1000. Lead-paragraph summary without loading the full article. Skips USWDS banners and skip-nav blocks above the first `<h1>`.

**Returns:** JSON `{title, path, summary, word_count, is_truncated}`.

### `get_table_of_contents`

```python
get_table_of_contents(zim_file_path: str, entry_path: str) -> str
```

Hierarchical TOC tree. Heading-id resolution falls through `id` → mw-headline anchor → preceding `<a name="">` → slug, returning `(id, source)` so consumers can distinguish real anchors from synthetic slugs.

**Returns:** JSON `{title, path, toc, heading_count, max_depth}`.

### `get_binary_entry`

```python
get_binary_entry(
    zim_file_path: str,
    entry_path: str,
    max_size_bytes: Optional[int] = None,
    include_data: bool = True,
) -> str
```

| Parameter | Range | Default |
|-----------|-------|---------|
| `max_size_bytes` | 1 - 100 MiB | 10 MiB |
| `include_data` | | `True` (set `False` for metadata-only) |

**Returns:** JSON `{path, title, mime_type, size, size_human, encoding, data, truncated}`. `data` is base64-encoded when included.

### `get_related_articles`

```python
get_related_articles(
    zim_file_path: str,
    entry_path: str,
    limit: int = 10,
) -> str
```

`limit` 1-100, default 10. Returns outbound link-graph neighbors — composed from `extract_article_links` with deduplication. Inbound discovery was removed (too expensive for interactive use; reach for full-text search).

In v1.0 this tool resolves relative hrefs against the source entry's directory, follows redirects to the resolved path, identifies the content namespace correctly on domain-scheme archives, and rejects self-referential refs.

**Returns:** JSON `{outbound_results: [...]}`.

---

## Search

### `search_zim_file`

```python
search_zim_file(
    zim_file_path: str,
    query: Optional[str] = None,    # required UNLESS cursor provided
    limit: Optional[int] = None,
    offset: int = 0,
    cursor: Optional[str] = None,
) -> str
```

| Parameter | Range | Notes |
|-----------|-------|-------|
| `query` | | required unless `cursor` is supplied (cursor carries the original query) |
| `limit` | 1-100 | default from config (10) |
| `offset` | ≥0 | overridden by `cursor` |
| `cursor` | opaque | NEW in v1.0; pass `next_cursor` from a prior result to resume |

If both `query` and `cursor` are supplied and they disagree, the tool returns a parameter-validation error rather than silently returning the wrong page.

**Returns:** JSON list of results. Subsequent pages include `next_cursor` until exhausted.

### `search_all`

```python
search_all(
    query: str,
    limit_per_file: Optional[int] = None,    # 1-50, default 5
    limit: Optional[int] = None,             # alias; limit_per_file wins
) -> str
```

Searches every ZIM file in the allowed directories at once and merges the results. Files that can't be searched (corrupt, no full-text index) are skipped without aborting the rest.

**Returns:** JSON `{per_file_results, files_searched, files_with_results, files_failed}`.

### `find_entry_by_title`

```python
find_entry_by_title(
    zim_file_path: str,
    title: str,
    cross_file: bool = False,
    limit: int = 10,
) -> str
```

| Parameter | Notes |
|-----------|-------|
| `cross_file` | If `True`, queries every allowed ZIM file |
| `limit` | 1-50, default 10 |

Cheaper than full-text search when the caller knows the title. Tries a normalized `C/<Title>` direct match first (fast path), then falls back to libzim's title-indexed suggestion search.

**Returns:** JSON `{query, results, fast_path_hit, files_searched}`.

---

## Server diagnostics

### `get_server_health`

```python
get_server_health() -> str
```

**Returns:** JSON with this shape:

```json
{
  "timestamp": "2026-05-02T15:30:00.000000",
  "status": "healthy",
  "server_name": "openzim-mcp",
  "uptime_info": {
    "process_id": "[REDACTED]",
    "started_at": "2026-05-02T15:00:00.000000"
  },
  "configuration": {
    "allowed_directories": 1,
    "cache_enabled": true,
    "config_hash": "abc12345..."
  },
  "cache_performance": {
    "enabled": true,
    "size": 42,
    "max_size": 100,
    "ttl_seconds": 3600,
    "hits": 1024,
    "misses": 256,
    "hit_rate": 0.8
  },
  "health_checks": {
    "directories_accessible": 1,
    "zim_files_found": 5,
    "permissions_ok": true
  },
  "recommendations": [],
  "warnings": []
}
```

`process_id` is **always** `"[REDACTED]"` — diagnostic output frequently lands in bug reports. Path entries inside warnings are also redacted.

### `get_server_configuration`

```python
get_server_configuration() -> str
```

**Returns:** JSON with this shape:

```json
{
  "configuration": {
    "server_name": "openzim-mcp",
    "allowed_directories": ["...zim-files"],
    "allowed_directories_count": 1,
    "cache_enabled": true,
    "cache_max_size": 100,
    "cache_ttl_seconds": 3600,
    "content_max_length": 100000,
    "content_snippet_length": 1000,
    "search_default_limit": 10,
    "config_hash": "<sha256>",
    "server_pid": "[REDACTED]"
  },
  "diagnostics": {
    "validation_status": "ok",
    "warnings": [],
    "recommendations": []
  },
  "timestamp": "2026-05-02T15:30:00.000000"
}
```

`server_pid` is **always** `"[REDACTED]"`. Allowed directories are shown as `...basename` to avoid leaking the canonical layout.

---

# MCP Prompts

Three slash-command workflows. See [openzim_mcp/tools/prompts.py](https://github.com/cameronrye/openzim-mcp/blob/main/openzim_mcp/tools/prompts.py).

User-supplied arguments are sanitized: ASCII control characters are replaced with spaces, backticks are stripped (template delimiter), and the value is capped at 200 characters before being interpolated. Apostrophes and double quotes are preserved (real entry paths contain them, e.g. `C/Schrödinger's_cat`).

### `/research`

```python
research(topic: str)
```

Workflow: `search_all` across archives, then `get_entry_summary` on the top hits, then ask the user which thread to pursue.

### `/summarize`

```python
summarize(zim_file_path: str, entry_path: str)
```

Workflow: `get_table_of_contents` → `get_entry_summary` → `extract_article_links`, combined into a TL;DR + section list + 5-10 most relevant outbound links.

### `/explore`

```python
explore(zim_file_path: str)
```

Workflow: `get_zim_metadata` → `list_namespaces` → `get_main_page` → `walk_namespace(namespace="C", limit=5)`. Produces a compact briefing.

If a prompt is invoked without required args (or args reduce to empty after sanitization), the response asks the user to supply them.

---

# MCP Resources

Three URI templates. See [openzim_mcp/tools/resource_tools.py](https://github.com/cameronrye/openzim-mcp/blob/main/openzim_mcp/tools/resource_tools.py).

### `zim://files`

JSON list of every ZIM file in the allowed directories. Same shape as `list_zim_files` output.

### `zim://{name}`

Overview of one ZIM file: metadata, namespace breakdown, and main-page preview (truncated to 2000 characters). `{name}` is the bare basename without `.zim` (e.g. `wikipedia_en_climate_change_mini_2024-06`).

### `zim://{name}/entry/{path}` *(new in v1.0)*

Single entry served with native MIME type:

- HTML / text entries → `text/html`, `text/plain`, `application/json`, etc., body as text.
- Binary entries (images, PDFs) → appropriate MIME, body as raw bytes (FastMCP base64-wraps).

**Encoding requirement:** clients MUST URL-encode `/` as `%2F` in the `{path}` segment because FastMCP's URI template engine treats `/` as a segment separator. Example:

```
zim://wikipedia_en/entry/A%2FClimate_change
```

A literal slash will fail to route. See the [Resources, Prompts, and Subscriptions guide](Resources-Prompts-Subscriptions) for full details.

---

# Resource subscriptions *(new in v1.0)*

Clients can subscribe to `zim://files` or `zim://{name}` and receive `notifications/resources/updated` whenever:

- A `.zim` file is added to or removed from an allowed directory (`zim://files`)
- A specific `.zim` file's mtime changes (`zim://{name}`)

Configuration:

| Env var | Default | Notes |
|---------|---------|-------|
| `OPENZIM_MCP_SUBSCRIPTIONS_ENABLED` | `true` | master switch |
| `OPENZIM_MCP_WATCH_INTERVAL_SECONDS` | `5` | 1-60 |

See [Resources, Prompts, and Subscriptions](Resources-Prompts-Subscriptions) for full client-side examples.

---

# Rate limiting

All tools are subject to a global token-bucket limiter (default 10 req/s, burst 20). Per-operation costs (defaults from `RATE_LIMIT_COSTS`):

| Operation | Cost |
|-----------|------|
| `get_binary_entry` | 3 |
| `search`, `search_with_filters`, `find_entry_by_title`, `get_related_articles` | 2 |
| All others (incl. per-entry charge for `get_zim_entries`) | 1 |

Tune via `OPENZIM_MCP_RATE_LIMIT__REQUESTS_PER_SECOND`, `__BURST_SIZE`, and `__PER_OPERATION_LIMITS`. See [Configuration Guide](Configuration-Guide#rate-limiting).

When the limit is exceeded, the tool returns a markdown error block with a `Retry-After` recommendation; it does not raise.

---

# Error responses

Every tool wraps exceptions and returns a markdown string starting with `**Parameter Validation Error**` or `**Operation Failed**`. There is no `{status, data, error}` envelope and no enumerated error-code table — the exception class hierarchy in [openzim_mcp/exceptions.py](https://github.com/cameronrye/openzim-mcp/blob/main/openzim_mcp/exceptions.py) is the canonical source:

- `OpenZimMcpError` — base
- `OpenZimMcpConfigurationError`
- `OpenZimMcpValidationError`
- `OpenZimMcpArchiveError`
- `OpenZimMcpRateLimitError`

Absolute filesystem paths in error messages are redacted to `...filename.zim` form. PIDs are redacted in diagnostics output. This means error text in v1.0 is safe to copy into bug reports.

---

**Need configuration help?** See [Configuration Guide](Configuration-Guide). **Deploying over HTTP?** See [HTTP and Docker Deployment](HTTP-and-Docker-Deployment). **Using resources / subscriptions?** See [Resources, Prompts, and Subscriptions](Resources-Prompts-Subscriptions).
