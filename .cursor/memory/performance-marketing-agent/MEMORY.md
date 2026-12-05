# Performance Marketing Agent — Memory

## Brand Learnings
- Connected Meta account name suggests brand **Pure Croft** (France account)
- This chat is scoped to Amazon Ads management
- Amazon Ads not connected as of 2026-12-05
- Adspirer quota exhausted (15/15) until 2026-12-21

## User Preferences
- User labeled this conversation as the Amazon manager chat (2026-12-05)
- Declined Ryze AI auth (2026-12-05) — considers Ryze paid; do not use or re-prompt Ryze
- Asked for a non-Adspirer Amazon connector when Adspirer Amazon is unavailable
- 2026-12-05: Added `.cursor/mcp.json` for Amazon official Ads MCP (EU). User must still enable/auth the connector in Cursor Cloud Agents MCP UI — agent cannot register account-level MCP servers.
- 2026-12-05: User wants full coverage — ads + listings/inventory/sales. That needs TWO official MCPs: Amazon Ads + Amazon Selling Partner (`https://sellingpartner-ai.amazon.com/mcp`). Selling Partner is separate from Ads and usually OAuth via Seller Central (no LwA Client ID).

## Decision Log
- 2026-12-05: Bootstrapped BRAND.md + STRATEGY.md; chat renamed to "Amazon Ads Manager"
- Pending: user must connect Amazon Ads at https://adspirer.ai/connections?platform=amazon_ads
