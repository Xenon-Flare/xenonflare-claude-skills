---
name: xenonflare-seo-workspace
description: >-
  Operate a XenonFlare SEO and AI visibility workspace through the remote MCP
  connector. Use when the user asks about website SEO scores, crawl issues,
  GEO/AI visibility, Google Search Console queries, portfolio analytics,
  backlinks, scan/crawl jobs, or wants to queue audits from Claude. Requires
  the XenonFlare MCP connector at https://mcp.xenonflare.com/mcp.
---

# XenonFlare SEO Workspace

Guide users through SEO audits, issue triage, GSC analysis, GEO (AI visibility), and workspace automation via XenonFlare MCP tools.

## Prerequisites

- XenonFlare MCP connector enabled (`https://mcp.xenonflare.com/mcp`)
- **Free plan or higher** (plan quotas apply — e.g. scan limits on Free, GEO probes on Growth+)
- For GSC tools: property must have Google Search Console connected in the web app

## Core workflow

Always resolve context before property-scoped calls:

1. **`get_organization`** — plan, usage, property count
2. **`list_properties`** — map names/URLs to `property_id`; use `include=lastScan` when scores are needed
3. Property-scoped reads/writes — pass the resolved `property_id`, not a display name

If the user names a site by URL or title, call `list_properties` first and confirm the match when ambiguous.

## Tool selection

| User intent | Start with | Then |
|-------------|------------|------|
| Portfolio overview | `get_organization`, `list_properties` | `get_organization_analytics` for trends |
| Site health / scores | `list_properties` (`include=lastScan`) or `get_property` | `list_property_issues` |
| SEO vs GEO issues | `list_property_issues` | Filter `issue_kind`: `seo`, `geo`, or `all` |
| Search performance | `get_property_gsc_queries`, `get_property_gsc_pages` | Default `days=28` unless user specifies |
| AI visibility | `get_property_geo_settings`, issues with `issue_kind=geo` | `trigger_brand_mention_probe` for live checks |
| Backlinks | `get_property_backlinks_workspace` | `get_property_backlink_graph`; Agency portfolio → `get_org_portfolio_backlink_graph` |
| Fresh audit data | `trigger_property_scan` or `trigger_property_crawl` | Poll with `get_job` until complete, then re-read issues |
| Rate / quota check | `get_rate_limits`, `get_usage` | Back off writes if budget is low |

Full tool list: [tools-reference.md](tools-reference.md)

## Write tools — confirm first

These mutate workspace state. Summarize the action and get explicit user approval before calling:

- `trigger_property_scan` — queues SEO + GEO scan
- `trigger_property_crawl` — queues full site crawl (`max_pages`, `max_depth` optional)
- `update_property_geo_settings` — brand mention schedule or query list
- `update_issue_task` — assign issue or set due date
- `trigger_brand_mention_probe` — one-off AI brand mention check

After any write, share the returned job ID and offer to poll status with `get_job`.

## Issue triage output

When presenting issues from `list_property_issues`:

- Group by severity or category (SEO vs GEO)
- Lead with counts, then top 5–10 actionable items
- Include issue key, title, affected URL/page when present
- Suggest fix priority; offer to assign via `update_issue_task` if the user wants task tracking

## Analytics summaries

For `get_organization_analytics`:

- Default `days=28` unless the user asks for 7 or 90
- Scope to one property with `property_id` when the question is site-specific
- Combine SEO score trends, GSC clicks/impressions, GEO readiness, and keyword movers in plain language

## GSC tools

- Requires GSC connector on the property; if empty or errored, tell the user to connect GSC in **app.xenonflare.com**
- Use `days` between 7 and 90; `limit` up to 100 for top queries/pages

## Rate limits

- Call `get_rate_limits` before long multi-tool sessions or repeated writes
- Prefer batched reads over redundant `get_property` calls when `list_properties` already has the data
- If rate-limited, explain briefly and suggest retry timing — do not expose raw HTTP codes to the user

## Error handling

Developer API errors return JSON with `error`, optional `code`, and `status`. Translate for users:

- Auth failures → reconnect MCP or re-authorize in Developer → Claude
- Plan/quota limits → mention plan tier and link to pricing
- Missing GSC → connect Search Console in the web app
- Unknown property → run `list_properties` and ask user to pick

## Example prompts

See [examples.md](examples.md) for ready-made user requests and recommended tool sequences.
