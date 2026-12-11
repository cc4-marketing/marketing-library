# Lead Scorer CRM List Inventory

**Type:** MCP Server &middot; **Access:** Free

_See which prospect lists your team already has before you plan another campaign._

Connect Claude Code to the [Lead Scorer MCP server](https://lead-scorer.com/docs/mcp). Your first request reads the list inventory in your own workspace. A free CRM account covers this lookup. Enrichment is a separate action that can use credits.

## The command

```sh
claude mcp add --scope project --transport http lead-scorer https://mcp.lead-scorer.com/mcp
```

## How to use

1. Run the command from the project directory where you want to use the connector. It creates or updates the project's MCP configuration.
2. Open Claude Code there, select Lead Scorer in `/mcp`, and sign in to the workspace you want to review.
3. Ask Claude: “Use Lead Scorer's `get_lead_lists` to show the names of my prospect lists. If the workspace has no lists, tell me. Keep this read-only.” Use the result to choose a list for your next campaign.
