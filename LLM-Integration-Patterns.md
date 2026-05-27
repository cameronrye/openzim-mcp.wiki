# LLM Integration Patterns

Best practices and patterns for integrating OpenZIM MCP with Large Language Models.

> All code examples in this guide use the **v2.0.0 8-tool surface** (`zim_query`, `zim_search`, `zim_get`, `zim_get_section`, `zim_browse`, `zim_metadata`, `zim_links`, `zim_health`). If you're still calling the v1 22-tool surface, see the [v1 → v2 migration table](https://github.com/cameronrye/openzim-mcp/blob/main/CHANGELOG.md#migrating-from-v1x--v2-beta) for the mechanical mapping.

## Overview

OpenZIM MCP is specifically designed for LLM integration, providing intelligent, structured access to offline knowledge bases. This guide covers proven patterns and best practices for maximizing effectiveness.

## Core Integration Principles

### 1. Progressive Discovery

Start broad, then narrow down based on results.

```
User: "Tell me about evolution"

LLM Strategy:
1. Search for "evolution" to get overview               → zim_search
2. Get article structure to understand scope            → zim_get(view="structure")
3. Extract specific sections based on user interest     → zim_get_section
4. Follow related links for deeper exploration          → zim_links(direction="related")
```

### 2. Context-Aware Retrieval

Use article structure and metadata to provide better context.

```
User: "What are the main mechanisms of evolution?"

LLM Strategy:
1. Get article structure for "Evolution"                → zim_get(view="structure")
2. Identify "Mechanisms" section
3. Retrieve that specific section                        → zim_get_section
4. Extract related links for detailed mechanisms         → zim_links
```

### 3. Smart Fallback

Leverage the smart retrieval system for robust access.

```
# The system automatically handles:
- "Natural Selection" → "Natural_selection"
- "DNA Replication" → "DNA_replication"
- "Café" → "Caf%C3%A9"
```

## Search Strategies

### Basic Search Pattern

```python
# 1. Start with broad search
search_results = zim_search(
    query="biology",
    zim_file_path=zim_path,
    limit=5,
)

# 2. Get detailed content for relevant results
for result in search_results.results:
    content = zim_get(
        zim_file_path=zim_path,
        entry_path=result.path,
    )
```

### Advanced Search with Filters

```python
# Search within specific namespace + content type
filtered_results = zim_search(
    query="evolution",
    zim_file_path=zim_path,
    namespace="C",            # Content articles only
    content_type="text/html",
    limit=10,
)
```

### Auto-Complete for Better Queries

```python
# Get suggestions for partial queries
suggestions = zim_search(
    query="bio",
    zim_file_path=zim_path,
    mode="suggest",
    limit=5,
)

# Use suggestions to refine search
for suggestion in suggestions.suggestions:
    refined = zim_search(query=suggestion, zim_file_path=zim_path)
```

### Title-First Lookup (skip search overhead)

When the LLM already has a likely article title, `zim_search(mode="title")` is much cheaper than full-text search — it tries the normalized `C/<Title>` direct match first (fast path), then falls back to libzim's title-indexed suggester:

```python
hit = zim_search(
    query="Photosynthesis",
    zim_file_path=zim_path,
    mode="title",
)
if hit.results:
    body = zim_get(zim_file_path=zim_path, entry_path=hit.results[0].path)
```

Set `cross_file=True` to query every allowed archive at once.

### Cross-Archive Search

Use `cross_file=True` instead of looping over files yourself — `zim_search` queries every ZIM in the allowed dirs and merges results in one call:

```python
# One round-trip across every ZIM file in the allowed dirs
results = zim_search(query="climate change", cross_file=True, limit=5)
# results.per_file_results groups hits by file
```

## Content Retrieval Patterns

### Structured Content Access

```python
# 1. Get article structure first
structure = zim_get(
    zim_file_path=zim_path,
    entry_path="C/Evolution",
    view="structure",
)

# 2. Present overview to user
overview = f"Article '{structure.title}' has {len(structure.headings)} sections"

# 3. Get specific section by ID (cheaper than full article)
section = zim_get_section(
    zim_file_path=zim_path,
    entry_path="C/Evolution",
    section_id=structure.headings[1].id,
)

# 4. Or fetch the full body with a cap
content = zim_get(
    zim_file_path=zim_path,
    entry_path="C/Evolution",
    max_content_length=50000,
)
```

### Cheap Context: Summary and TOC

`zim_get(view="summary")` returns the lead paragraph(s) without loading the full body. `zim_get(view="toc")` returns a hierarchical TOC tree. Both are excellent "what's in this article?" probes before deciding to fetch the full content:

```python
toc = zim_get(zim_file_path=zim_path, entry_path=entry_path, view="toc")
summary = zim_get(zim_file_path=zim_path, entry_path=entry_path, view="summary")
```

### Link-Based Exploration

```python
# All outbound links (internal + external + media)
links = zim_links(
    zim_file_path=zim_path,
    entry_path="C/Biology",
    direction="outbound",
)

# Or deduplicated outbound link-graph neighbors (replaces v1 get_related_articles)
related = zim_links(
    zim_file_path=zim_path,
    entry_path="C/Biology",
    direction="related",
    limit=10,
)
```

`direction="inbound"` lands in v2.5 with the link-graph sidecar — not available in v2.0.

## User Experience Patterns

### Conversational Knowledge Exploration

**Pattern**: Guide users through knowledge discovery

```
User: "I want to learn about biology"

LLM Response:
1. "I found several biology topics. Here are the main areas:"
2. Present structured overview from zim_get(view="structure")
3. "Which area interests you most?"
4. Based on response, dive deeper into specific sections via zim_get_section
```

### Research Assistant Pattern

**Pattern**: Help users research specific topics

```
User: "I'm writing about evolutionary mechanisms"

LLM Strategy:
1. Search for "evolutionary mechanisms"              → zim_search
2. Get article structure to identify key mechanisms   → zim_get(view="structure")
3. Extract content for each mechanism                → zim_get_section
4. Find related articles for additional context      → zim_links(direction="related")
5. Provide structured summary with sources
```

### Question-Answering Pattern

**Pattern**: Answer specific questions using knowledge base

```
User: "What is natural selection?"

LLM Strategy:
1. Search for "natural selection"                    → zim_search(mode="title") if confident, fulltext otherwise
2. Get the main article content                      → zim_get
3. Extract definition and key points                 → zim_get(view="summary") for opening paragraph
4. Provide concise answer with option to explore further
```

## Performance Optimization Patterns

### Efficient Content Loading

```python
# Use appropriate content limits
small_preview = zim_get(
    zim_file_path=zim_path,
    entry_path=article_path,
    max_content_length=5000,   # For previews
)

full_content = zim_get(
    zim_file_path=zim_path,
    entry_path=article_path,
    max_content_length=100000,  # For full reading
)
```

### Batch Retrieval (HTTP-friendly)

`zim_get(entry_paths=[...])` takes up to 50 entries per call with per-entry success/failure. Per-entry failures don't abort the batch — particularly valuable over HTTP transport where round-trip cost dominates:

```python
# Bare-string shape for single-archive batches
batch = zim_get(
    zim_file_path=zim_path,
    entry_paths=["C/Biology", "C/Evolution", "C/Genetics"],
)
hits = [r for r in batch.results if r.success]
```

Rate limiting is charged **per-entry**, not per batch — a 50-entry batch costs 50 slots.

### Cache-Friendly Patterns

```python
# Reuse common queries to benefit from caching
popular_topics = ["Biology", "Physics", "Chemistry"]

for topic in popular_topics:
    # These will be cached for faster subsequent access
    zim_search(query=topic, zim_file_path=zim_path)
```

## Specialized Use Cases

### Educational Content Delivery

```python
def create_lesson_plan(topic):
    # 1. Get topic overview
    overview = zim_search(query=topic, zim_file_path=zim_path, limit=1)

    # 2. Get article structure for curriculum planning
    structure = zim_get(
        zim_file_path=zim_path,
        entry_path=overview.results[0].path,
        view="structure",
    )

    # 3. Prepare related topics for exploration
    links = zim_links(
        zim_file_path=zim_path,
        entry_path=overview.results[0].path,
        direction="outbound",
    )

    return {
        "overview": overview,
        "structure": structure,
        "related_topics": links.outbound_links,
    }
```

### Research and Analysis

```python
def research_topic(topic, depth="medium"):
    results = []

    # 1. Initial search
    primary_results = zim_search(query=topic, zim_file_path=zim_path, limit=10)

    # 2. Get detailed content and related links
    for result in primary_results.results:
        content = zim_get(zim_file_path=zim_path, entry_path=result.path)
        related = zim_links(
            zim_file_path=zim_path,
            entry_path=result.path,
            direction="related",
            limit=5,
        )

        results.append({
            "content": content,
            "related": related.related,
        })

    return results
```

### Content Summarization

```python
def summarize_topic(topic):
    # 1. Get main article
    search_results = zim_search(query=topic, zim_file_path=zim_path, limit=1)
    main_path = search_results.results[0].path

    # 2. Lead-paragraph summary (cheap)
    summary = zim_get(zim_file_path=zim_path, entry_path=main_path, view="summary")

    # 3. TOC for key sections
    toc = zim_get(zim_file_path=zim_path, entry_path=main_path, view="toc")

    # 4. Extract top-level sections
    key_sections = [s for s in toc.toc if s.level <= 2]

    # 5. Pull each section by its ID
    section_bodies = [
        zim_get_section(
            zim_file_path=zim_path,
            entry_path=main_path,
            section_id=s.id,
        )
        for s in key_sections
    ]

    return {
        "title": toc.title,
        "summary": summary,
        "key_sections": key_sections,
        "section_bodies": section_bodies,
    }
```

## Error Handling Patterns

### Structured Tool Errors

OpenZIM MCP v2 tools return **structured `ToolErrorPayload` objects**, not exceptions. The payload has `{status: "error", operation, message, hint?}`. Smart retrieval already handles "wrong path" cases automatically — see [Smart Retrieval System Guide](Smart-Retrieval-System-Guide).

```python
def robust_content_access(entry_path):
    # zim_get already runs smart-retrieval fallback internally —
    # if direct access fails, it tries search-derived candidate terms.
    result = zim_get(zim_file_path=zim_path, entry_path=entry_path)

    # When smart retrieval bails, the result is a ToolErrorPayload dict.
    if isinstance(result, dict) and result.get("status") == "error":
        # Title-mode search is the cheapest "I have a name, give me the path" fallback.
        hit = zim_search(
            query=entry_path.split("/")[-1],
            zim_file_path=zim_path,
            mode="title",
        )
        if hit.results:
            return zim_get(zim_file_path=zim_path, entry_path=hit.results[0].path)
        return None

    return result
```

For programmatic checks, the underlying exception class hierarchy lives in [openzim_mcp/exceptions.py](https://github.com/cameronrye/openzim-mcp/blob/main/openzim_mcp/exceptions.py): `OpenZimMcpArchiveError`, `OpenZimMcpValidationError`, `OpenZimMcpRateLimitError`, `OpenZimMcpConfigurationError`. They're caught at the tool boundary; you don't see them on the wire.

### Progressive Content Loading

```python
def progressive_content_load(entry_path):
    # Start with structure (cheap)
    structure = zim_get(zim_file_path=zim_path, entry_path=entry_path, view="structure")

    # Get a preview
    preview = zim_get(
        zim_file_path=zim_path,
        entry_path=entry_path,
        max_content_length=2000,
    )

    # Full content only if needed
    if user_wants_full_content:
        full_content = zim_get(
            zim_file_path=zim_path,
            entry_path=entry_path,
            max_content_length=100000,
        )
        return full_content

    return preview
```

## Monitoring and Analytics

### Performance Tracking

```python
# zim_health returns combined server health + configuration + loaded archives
health = zim_health()
cache_hit_rate = health.health.cache_performance.hit_rate

if cache_hit_rate < 0.7:
    # Adjust caching strategy — see Performance Optimization Guide
    pass
```

Note `health.cache_performance` (not `cache`); fields are `enabled, size, max_size, ttl_seconds, hits, misses, hit_rate`. `process_id` / `server_pid` are `[REDACTED]`.

### Usage Analytics

```python
# Track popular content
popular_searches = track_search_patterns()
popular_articles = track_article_access()

# Optimize based on usage patterns
```

## Best Practices Summary

### Do's

1. **Start with search** before direct access
2. **Use `view="structure"` or `view="toc"`** to understand content organization cheaply
3. **Use `view="summary"` for lead-paragraph previews** before fetching full bodies
4. **Use `zim_get_section`** when you already have a section ID — much cheaper than fetching the whole article
5. **Leverage caching** by reusing common queries
6. **Handle structured tool errors** with `isinstance(result, dict) and result.get("status") == "error"`
7. **Monitor performance** via `zim_health` and adjust limits accordingly
8. **Use appropriate content limits** (`max_content_length`) for different use cases
9. **Use `zim_links(direction="related")`** for content discovery
10. **Provide progressive disclosure** of information

### Don'ts

1. **Don't assume exact paths** — use smart retrieval
2. **Don't ignore article structure** — it provides valuable context
3. **Don't request excessive content** — use appropriate limits
4. **Don't ignore cache performance** — monitor and optimize
5. **Don't hardcode file paths** — make them configurable
6. **Don't skip error handling** — always have fallbacks
7. **Don't overwhelm users** — provide structured, digestible information
8. **Don't fetch full articles when a section will do** — `zim_get_section` is your friend

## Advanced Integration Techniques

### Namespace Iteration

`zim_browse(mode="page")` samples (caps at limit on large namespaces). For exhaustive iteration use `mode="walk"`, which is deterministic cursor pagination by entry ID:

```python
cursor = None
while True:
    page = zim_browse(
        zim_file_path=zim_path,
        namespace="M",
        mode="walk",
        cursor=cursor,
        limit=200,
    )
    process(page.entries)
    if page.done:
        break
    cursor = page.next_cursor
```

### MCP Prompts

Three pre-built workflow prompts are always available regardless of mode (Simple or Advanced):

- `/research <topic>` — `zim_search(cross_file=True)` → `zim_get(view="summary")` on top hits → ask which thread to pursue
- `/summarize <zim_file_path> <entry_path>` — `zim_get(view="toc")` + `zim_get(view="summary")` + `zim_links(direction="outbound")` combined
- `/explore <zim_file_path>` — `zim_metadata` → `zim_get(main_page=True)` → `zim_browse(namespace="C", mode="walk", limit=5)` — high-level briefing of one archive

If your client supports MCP prompts, surface these as slash commands rather than reimplementing the workflows in your own orchestration.

### MCP Resources

Three URI templates also always available:

- `zim://files` — JSON list of every ZIM file
- `zim://{name}` — overview of one ZIM (metadata, namespace summary, main-page preview)
- `zim://{name}/entry/{path}` — single entry served with native MIME type (HTML, JSON, image, PDF)

The per-entry resource is great for clients that render content directly (browsers, image viewers). **Clients MUST URL-encode `/` as `%2F`** in the path segment because the URI template engine treats `/` as a separator. Example: `zim://wikipedia_en/entry/A%2FClimate_change`.

Subscribe to `zim://files` or `zim://{name}` for `notifications/resources/updated` when the directory or file changes — see [Resources, Prompts, and Subscriptions](Resources-Prompts-Subscriptions).

### Simple Mode Considerations

In Simple mode (the default), only `zim_query` is exposed — pass a natural-language query and the server's intent parser routes to the right underlying operation. If your host LLM is small or struggles with large tool catalogs, prefer Simple mode and let the parser do the routing. For LLMs that handle the full 8-tool surface, switch to Advanced mode (`OPENZIM_MCP_TOOL_MODE=advanced`) for fine-grained control.

**The v2.0.0 8-tool surface fits comfortably below the [MCP Tax](https://www.mmntm.net/articles/mcp-context-tax) pain band (~23.5KB vs the 25–50KB band)** — most 7-8B class open-weights models dispatch reliably against it. The 22-tool v1 surface (~36KB) sat squarely inside the band; if you saw dispatch confusion on v1 with a small model, v2 should be substantially better.

### Contextual Content Assembly

```python
# Assemble context from a single article + its outbound neighbours
def create_comprehensive_answer(zim_path, entry_path):
    body = zim_get(zim_file_path=zim_path, entry_path=entry_path)
    related = zim_links(
        zim_file_path=zim_path,
        entry_path=entry_path,
        direction="related",
        limit=10,
    )
    return body, related.related
```

---

**Next steps:**

- **[API Reference](API-Reference)** — full v2.0.0 tool signatures
- **[Performance Optimization](Performance-Optimization-Guide)** — cache tuning, rate limiting, batching
- **[Smart Retrieval System](Smart-Retrieval-System-Guide)** — how the search-fallback path resolution works
