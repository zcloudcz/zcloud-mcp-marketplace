# zcloud-mcp-marketplace

Claude plugin marketplace.

## Plugins

| Plugin | What it does |
|---|---|
| `make-website` | Guided website creation: structured intake, parallel design variants, SEO basics. Publishing (GitHub Pages, DNS, Search Console) runs in Claude Code with the ghwm MCP server; elsewhere the skill ends with a handoff package. |

| `aigile` | AIgile project and Kanban board (https://aigile.zcloud.cz): remote MCP server `https://mcp.aigile.zcloud.cz/mcp` with OAuth sign-in (no API key) and a skill for the agent work loop (next task, claim, heartbeat, comment, complete). |

## Install

- **claude.ai / Claude Design / Cowork:** Settings → Plugins → Add marketplace →
  *Add from a repository* → paste this repo's URL.
- **Claude Code:** `/plugin marketplace add zcloudcz/zcloud-mcp-marketplace`
