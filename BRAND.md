# Pure Croft — Paid Media Workspace

## Brand Overview
Working brand name inferred from connected Meta account: **Pure Croft** (France-facing Meta ad account). This chat is dedicated to **Amazon Ads** management (Sponsored Products, Sponsored Brands, Sponsored Display).

No local brand docs were found in the repo beyond a placeholder GitHub profile README. Fill in products, ASINs, margins, and brand voice when available.

## Brand Voice
No brand voice docs found — add guidelines to this folder to improve ad copy quality (Sponsored Brands headlines, Display creatives, review-mined angles).

## Target Audiences
Not yet specified. For Amazon, audiences are primarily search/intent (keywords) and product/category targeting rather than demographic audiences. Capture shopper language from search-term reports once Amazon is connected.

## Active Platforms
- Google Ads: not connected
- Meta Ads: connected — Pure Croft France Account — Active (not the focus of this chat)
- LinkedIn Ads: not connected
- TikTok Ads: not connected
- **Amazon Ads: not connected** via Adspirer — https://adspirer.ai/connections?platform=amazon_ads
- Preferred alternate (Ryze declined / paid): Amazon’s official Ads MCP
  - Project config: `.cursor/mcp.json` → EU endpoint `https://advertising-ai-eu.amazon.com/mcp` (Pure Croft France)
  - NA / FE if needed: `https://advertising-ai.amazon.com/mcp` · `https://advertising-ai-fe.amazon.com/mcp`
  - Cloud Agents: add the same URL as a custom HTTP MCP server, then complete Login with Amazon (requires Amazon Ads API / LwA app access)
- Do not use Ryze AI for this workspace unless the user asks again
- ChatGPT Ads: not connected
- Microsoft Advertising: not connected
- Walmart Connect: not connected

## Budget & Guardrails
- Monthly total: Not specified — ask user
- Platform allocation: Amazon-first for this workspace chat
- Target ACoS: Not specified — ask for product margin before judging ACoS
- Max daily budget per new campaign: Not specified — confirm before create
- Budget unit: account currency as a decimal (never cents)

## KPI Targets
- Primary goal (Amazon): sales / ACoS efficiency (confirm with user)
- Target ACoS / TACoS: Not specified
- Secondary: search-term harvest from AUTO → EXACT winners; negatives on zero-sale spend

## Current Performance Snapshot
| Platform | Campaigns | Monthly Spend | CTR | CPA / ACoS | ROAS |
|----------|-----------|---------------|-----|------------|------|
| Amazon Ads | — | — | — | — | — (not connected) |
| Meta Ads | — | — | — | — | — (quota exhausted; pull after Dec 21, 2026) |

Adspirer usage at setup: **15 / 15** tool calls used this billing period (resets December 21, 2026).

## Key Findings from Existing Campaigns
- Amazon Ads not connected — no SP/SB/SD campaigns readable yet
- Cannot list Amazon profiles or pull performance until OAuth is completed
- Once connected: start with `list_amazon_profiles` → `list_amazon_campaigns` → `get_amazon_campaign_performance` / `get_amazon_search_terms`

## Competitors
Not specified

## Seasonality
Not specified

## Notes
- This conversation is the **Amazon Ads Manager** chat — prefer Amazon tools and Amazon-first recommendations
- Safety: create campaigns paused; confirm before resume, budget raises, bid changes, or any spend-affecting action
- ACoS quality depends on margin — always ask before calling an ACoS good/bad
- Amazon reporting lags ~48h; do not treat same-day dips as trends
- Gaps: Amazon not connected; no brand voice; no ASINs/SKUs; no budget/KPI targets; Adspirer quota exhausted until Dec 21, 2026

## Strategy
Active strategy directives are maintained in `STRATEGY.md`. All skills and agents read that file before campaign creation, keyword research, and ad copy generation.
