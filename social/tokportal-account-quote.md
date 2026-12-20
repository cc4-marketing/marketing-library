# TokPortal Account Quote

**Type:** MCP Server &middot; **Access:** Free &middot; **Live page:** (added when it ships on the site)

_Check the cost of one managed TikTok or Instagram account before planning a launch._

The same launch can have different costs in different workspaces. This read-only request shows the upfront cost, recurring terms and any gap between the quote and your available credits. A TokPortal account is required. The quote is free. Managed accounts and video slots are paid services.

## The prompt

```text
Give me a free quote for one managed account. Ask me which country and whether I want TikTok or Instagram if I haven't said. Use tokportal_quote_account to show the upfront cost, recurring costs, workspace balance and any missing credits. Explain the next step, then stop. Do not place an order.
```

## How to use

1. Follow the [TokPortal setup guide](https://developers.tokportal.com/mcp) to add the remote server to Claude Code. Sign in to the workspace you want to check and choose read-only access.
2. Paste the prompt. When asked, choose TikTok or Instagram and specify the country. Keep credentials out of the conversation.
3. Check the initial cost and recurring terms separately. If the balance is unavailable, treat the gap as unknown. Stop at the quote.
