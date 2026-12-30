# Lister MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-listerai-lister-mcp-a0141454/badge.svg)](https://www.tensorblock.co/mcp/servers/github-listerai-lister-mcp-a0141454)

Top 10 rankings of software, AI tools and agencies, with a verdict on every company.

- **Address:** `https://www.lister.ai/api/mcp`
- **Type:** Streamable HTTP, hosted. There is nothing to install.
- **Sign-in:** none, and no key
- **Website:** https://www.lister.ai
- **Official MCP registry:** `ai.lister/rankings`

Lister publishes top 10 rankings of software, AI tools and agencies. An assistant can search rankings by topic, read all ten companies in order with a written verdict on each, or look up one company and see every ranking it appears in.

## Connect

**Claude Code**

```sh
claude mcp add --transport http lister https://www.lister.ai/api/mcp
```

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "lister": { "url": "https://www.lister.ai/api/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "lister": { "type": "http", "url": "https://www.lister.ai/api/mcp" }
  }
}
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/listerai/lister-mcp
```

**Claude and ChatGPT on the web:** add a custom connector and paste `https://www.lister.ai/api/mcp`.

## Tools

| Tool | What it does |
|---|---|
| `search_rankings` | Find rankings by topic or company name |
| `get_ranking` | One ranking in full, all ten companies in order |
| `get_company` | One company and its position on every ranking it is in |
| `how_to_get_listed` | How to ask for a listing, and what to send |

## Things to ask

- What are the top CRM tools on Lister?
- Read me the ranking of AI meeting notes tools.
- Which Lister rankings include Ahrefs?

## Without MCP

See every address in the API:

```sh
curl "https://www.lister.ai/openapi.json"
```

- API description: https://www.lister.ai/openapi.json
- For language models: https://www.lister.ai/llms.txt
- For AI agents: https://www.lister.ai/llms.txt
- Agent card (A2A): https://www.lister.ai/.well-known/agent-card.json

## What is in this repository

The connection details for the hosted server: `server.json` for MCP registries, `gemini-extension.json` for Gemini CLI, and a skill in `skills/`. The server itself runs at https://www.lister.ai.

Questions or a mistake to report: open an issue or write to hello@lister.ai.
