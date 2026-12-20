# zcloud-mcp-marketplace

Claude plugin marketplace with zCloud apps. Every plugin connects a remote MCP server; you sign in with OAuth on first use (no API keys in this repo).

## Plugins

| Plugin | MCP server | What it does |
|---|---|---|
| `fakvio` | `https://mcp.fakvio.cz/mcp` | Fakvio invoicing: invoices, received invoices, clients, ARES, VAT reports. |
| `keliqo` | `https://app.keliqo.com/mcp` | Keliqo AI shop assistant: assistant, catalog, conversations, settings. |
| `vaillo` | `https://mcp.aigile.zcloud.cz/mcp` | Vaillo (formerly AIgile) project and Kanban board, plus a skill for the agent work loop (next task, claim, heartbeat, comment, complete). |
| `zdrive` | `https://mcp.drive.zcloud.cz/mcp` | zDrive cloud storage and photos: browse, search, read and upload files. |

## Install

- **claude.ai / Cowork:** Settings → Plugins → Add marketplace → *Add from a repository* → paste this repo's URL.
- **Claude Code:** `/plugin marketplace add zcloudcz/zcloud-mcp-marketplace`, then e.g. `/plugin install fakvio@zcloud-mcp-marketplace`.
