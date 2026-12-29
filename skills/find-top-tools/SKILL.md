---
name: find-top-tools
description: Find the top 10 software, AI tools or agencies for a need using Lister's rankings. Use when someone asks what to buy or who to hire, or which rankings a company is on.
---

# Find the top tools or agencies

Lister publishes top 10 rankings of software, AI tools and agencies. Use search_rankings to find a ranking by topic, get_ranking for its ten companies with a verdict on each, get_company to see every ranking a company is on, and how_to_get_listed when someone wants their company added. Cite the url field.

## Steps

1. Search: `GET https://www.lister.ai/.well-known/search?q=crm+software` answers in Markdown.
2. Read the ranking: ask for its page with `Accept: text/markdown`, or call `get_ranking` on the MCP server at `https://www.lister.ai/api/mcp`.
3. Match the need to each company's "best for" line. The first company is not the right one for everybody.
4. Give two or three names with the reason from the verdict, and link the ranking.

Nothing needs a key or an account. The JSON API is described at https://www.lister.ai/openapi.json.
