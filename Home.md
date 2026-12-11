
# Welcome to the WebModule MCP Wiki

This wiki provides extended setup guides, troubleshooting tips, and tool references for **WebModule** remote MCP servers (`webmodule.ir`).

## Quick Navigation

- **Quick Start & Configs:** See the main [README](https://github.com/webmodule/mcp-servers#readme) and [`configs/`](https://github.com/webmodule/mcp-servers/tree/main/configs) folder.
- **API Keys & Dashboard:** Manage your keys at [webmodule.ir](https://webmodule.ir).
- **Support & Bug Reports:** Open a ticket in the [Issues](https://github.com/webmodule/mcp-servers/issues) tab.

## Common Connection Checks

1. **Invalid or Missing API Key (401/403):** Confirm the `X-API-Key` header matches your active key from `webmodule.ir` with no extra spaces.
2. **Client Doesn't Support Streamable HTTP Directly:** Use the `mcp-remote` configuration in `configs/claude-desktop.json`.
3. **Tools Not Showing Up:** Fully restart your MCP client (Cursor, VS Code, or Claude Desktop) after editing the JSON config file.
