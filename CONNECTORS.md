# Connectors

## How tool references work

Plugin files use `~~category` as a placeholder for whatever tool the user connects in that category. For example, `~~design` might mean Figma, Canva, or another design platform with an MCP server.

Plugins are **tool-agnostic** — they describe workflows in terms of categories (design, chat, knowledge base, etc.) rather than specific products. The `.mcp.json` pre-configures specific MCP servers, but any MCP server in that category works.

## Connectors for this plugin

| Category | Placeholder | Included servers | Other options |
|----------|-------------|------------------|---------------|
| Chat | `~~chat` | Slack | Microsoft Teams |
| Design | `~~design` | Figma, Canva | Adobe XD, Framer |
| Knowledge base | `~~knowledge base` | Notion | Confluence, Coda |
| Product analytics | `~~product analytics` | Amplitude | Mixpanel, Heap |
