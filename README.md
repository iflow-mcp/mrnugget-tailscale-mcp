# Tailscale MCP Server

A Model Context Protocol (MCP) server that enables AI assistants like Claude to query and interact with your Tailscale network status.

## Features

- **Network Status**: Get real-time status of all devices in your Tailscale network
- **Device Information**: Query detailed information about specific devices
- **Multiple Transports**: Support for both STDIO and HTTP/SSE transports
- **Structured Data**: Parse and present Tailscale data in a clean, readable format

## Tools

The server exposes two MCP tools:

### `get_tailscale_status`
Get the status of all Tailscale devices in your network, including:
- Device names and DNS names
- IP addresses
- User information
- Operating systems
- Online/offline status
- Last seen timestamps
- Network traffic statistics (bytes sent/received)

### `get_device_info`
Get detailed information about a specific Tailscale device by name.

**Parameters:**
- `device_name` (string): The name of the Tailscale device to query

## Requirements

- Python 3.13+
- Tailscale installed at `/Applications/Tailscale.app/Contents/MacOS/Tailscale` (macOS)
- [uv](https://github.com/astral-sh/uv) for dependency management

## Installation

1. Clone the repository:
```bash
git clone https://github.com/mrnugget/tailscale-mcp.git
cd tailscale-mcp
```

2. Install dependencies with uv:
```bash
uv sync
```

## Usage

### STDIO Transport (Default)

Run the server with STDIO transport for direct integration with MCP clients:

```bash
uv run python tailscale.py
```

### HTTP/SSE Transport

Run the server with HTTP transport for web-based access:

```bash
uv run python tailscale.py --transport http --port 4001
```

## Configuration

### Claude Desktop

Add the following to your Claude Desktop configuration file:

**macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`

**Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "tailscale": {
      "command": "uv",
      "args": [
        "--directory",
        "/path/to/tailscale-mcp",
        "run",
        "python",
        "tailscale.py"
      ]
    }
  }
}
```

Replace `/path/to/tailscale-mcp` with the actual path to your cloned repository.

## Example Usage with Claude

Once configured, you can ask Claude questions like:

- "What devices are on my Tailscale network?"
- "Show me the status of all my Tailscale devices"
- "Get information about my device named 'laptop'"
- "Which of my Tailscale devices are online?"

## Development

The server is built using [FastMCP](https://github.com/jlowin/fastmcp), a Python framework for building MCP servers.

### Project Structure

- `tailscale.py`: Main server implementation
- `pyproject.toml`: Project metadata and dependencies
- `uv.lock`: Locked dependency versions

## License

MIT

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
