# Quick Start Tutorial

Get up and running with OpenZIM MCP in just a few minutes! This tutorial will walk you through your first successful setup and usage.

## What You'll Learn

- How to set up OpenZIM MCP with a test ZIM file
- How to configure your MCP client
- How to perform basic searches and content retrieval
- How to verify everything is working correctly

## Time Required: ~10 minutes

## Before You Start

Make sure you have completed the [Installation Guide](Installation-Guide) and have:

- OpenZIM MCP installed (`pip install openzim-mcp`)
- Python 3.12+ available
- A ZIM file downloaded (we'll help you get one if needed)

## Step 1: Get a Test ZIM File

### Option A: Download a Small Test File

```bash
# Create a directory for ZIM files
mkdir ~/zim-files
cd ~/zim-files

# Download a small Wikipedia subset (recommended for testing)
# Visit: https://browse.library.kiwix.org/
# Search for "Wikipedia English Top 100" (~300MB)
# Download and save to ~/zim-files/
```

### Option B: Use Our Test Data (Development)

```bash
# From your openzim-mcp directory (if installed from source)
make download-test-data

# This downloads small test ZIM files to tests/data/
```

## Step 2: Start the Server

**Standard Installation (Simple mode — the default):**

```bash
# Start the server with your ZIM files directory
openzim-mcp ~/zim-files

# Or using the module
python -m openzim_mcp ~/zim-files

# You should see two log lines like:
# 2026-05-27 15:30:00,000 - openzim_mcp.main - INFO - OpenZIM MCP server started in SIMPLE mode (1 intelligent tool)
# 2026-05-02 15:30:00,001 - openzim_mcp.main - INFO - Allowed directories: /home/user/zim-files
```

By default the server runs in **Simple mode**, which exposes one natural-language tool (`zim_query`). Phrase requests as questions ("list available ZIM files", "search for biology") and the server routes them to the right underlying operation. To get the full v2.0.0 8-tool surface (`zim_query`, `zim_search`, `zim_get`, `zim_get_section`, `zim_browse`, `zim_metadata`, `zim_links`, `zim_health`), pass `--mode advanced`:

```bash
openzim-mcp --mode advanced ~/zim-files
```

For network access (long-running service, browser clients, Docker), use `--transport http` and see [HTTP and Docker Deployment](HTTP-and-Docker-Deployment).

**Development Installation:**

```bash
# Navigate to your openzim-mcp directory
cd /path/to/openzim-mcp

# Start the server with your ZIM files directory
uv run python -m openzim_mcp ~/zim-files
```

## Step 3: Configure Your MCP Client

### For Claude Desktop

1. **Find your configuration file**:
   - **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
   - **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - **Linux**: `~/.config/claude/claude_desktop_config.json`

2. **Add OpenZIM MCP configuration**:

**Standard Installation (Recommended):**

```json
{
  "mcpServers": {
    "openzim-mcp": {
      "command": "openzim-mcp",
      "args": ["/path/to/your/zim-files"]
    }
  }
}
```

**Development Installation:**

```json
{
  "mcpServers": {
    "openzim-mcp": {
      "command": "uv",
      "args": [
        "--directory",
        "/path/to/your/openzim-mcp",
        "run",
        "python",
        "-m",
        "openzim_mcp",
        "/path/to/your/zim-files"
      ]
    }
  }
}
```

3. **Restart Claude Desktop**

### For Other MCP Clients

**Standard Installation:**

```bash
openzim-mcp /path/to/zim-files
```

**Development Installation:**

```bash
uv run python -m openzim_mcp /path/to/zim-files
```

## Step 4: Test Basic Functionality

### Test 1: List Available ZIM Files

In your MCP client, try:

```
Can you list the available ZIM files?
```

**Expected Response**: A list of ZIM files in your directory with details like size and modification date.

### Test 2: Search for Content

```
Search for "biology" in the ZIM files
```

**Expected Response**: Search results showing articles related to biology with snippets and paths.

### Test 3: Get Specific Content

```
Get the content of the "Biology" article from the ZIM file
```

**Expected Response**: The full content of the Biology article with proper formatting.

## Step 5: Explore Advanced Features

### Smart Retrieval

Try accessing an article with different path formats:

```
Get the article "Test Article" from the ZIM file
```

The system will automatically handle path encoding differences (spaces vs underscores, etc.).

### Namespace Browsing

```
Browse the C namespace in the ZIM file, show me the first 10 entries
```

### Article Structure

```
Show me the structure and headings of the "Evolution" article
```

### Search Suggestions

```
Give me search suggestions for "bio"
```

## Step 6: Verify Everything Works

### Health Check

In Simple mode (default), phrase as a question:

```
What's the server health and cache performance?
```

In Advanced mode, the LLM can call `zim_health` directly (the v2.0.0 consolidation of `get_server_health` + `get_server_configuration` + `list_zim_files`).

**Expected Response**: JSON with `status`, `cache_performance`, `health_checks`, and any warnings/recommendations. `process_id` will be `[REDACTED]`.

### Performance Test

```
Search for "computer" and then get the full content of one of the results
```

This tests both search and content retrieval functionality.

## Success! What's Next?

Congratulations! You now have OpenZIM MCP running successfully. Here's what you can explore next:

### Learn More

- **[API Reference](API-Reference)** - Explore all available tools
- **[LLM Integration Patterns](LLM-Integration-Patterns)** - Best practices for AI integration
- **[Configuration Guide](Configuration-Guide)** - Customize your setup

### Advanced Usage

- **[Performance Optimization](Performance-Optimization-Guide)** - Optimize for production
- **[Security Best Practices](Security-Best-Practices)** - Secure your deployment
- **[Architecture Overview](Architecture-Overview)** - Understand the system design

### Development

- **[Contributing Guidelines](https://github.com/cameronrye/openzim-mcp/blob/main/CONTRIBUTING.md)** - contribute, run tests, and use the dev workflow

## Troubleshooting

### Common Issues

**"No ZIM files found"**

- Verify ZIM files are in the correct directory
- Check file permissions
- Ensure files have `.zim` extension

**"Server not responding"**

- Check if the server process is running
- Verify the correct path in MCP client configuration
- Look for error messages in the server output

**"Permission denied"**

- Ensure the user has read access to ZIM files directory
- Check directory permissions

### Getting Help

- **[Troubleshooting Guide](Troubleshooting-Guide)** - Detailed solutions
- **[GitHub Issues](https://github.com/cameronrye/openzim-mcp/issues)** - Report bugs
- **[GitHub Discussions](https://github.com/cameronrye/openzim-mcp/discussions)** - Ask questions

## Pro Tips

1. **Start Small**: Use smaller ZIM files (100-500MB) for initial testing
2. **Monitor Performance**: Use the health check tools to monitor cache performance
3. **Experiment**: Try different search terms and content types to understand capabilities
4. **Read the Logs**: Server logs provide valuable debugging information

---

**Great job!** You're now ready to harness the full power of OpenZIM MCP for your AI applications. Happy exploring!