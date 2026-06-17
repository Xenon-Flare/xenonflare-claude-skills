# XenonFlare MCP tools reference

Server: `https://mcp.xenonflare.com/mcp`

## Read tools

| Tool | Description | Key parameters |
|------|-------------|----------------|
| `get_organization` | Workspace plan, usage, property totals | — |
| `list_properties` | All websites with SEO/GEO scores | `limit`, `include` (e.g. `lastScan`, `gsc`) |
| `get_property` | Single property details | `property_id`, `include` |
| `list_property_issues` | SEO + GEO issues from latest scan | `property_id`, `status`, `issue_kind`, `limit` |
| `list_jobs` | Recent crawl, scan, background jobs | `status`, `limit` |
| `get_job` | Poll one job by ID | `job_id` |
| `get_rate_limits` | Remaining Developer API budget | — |
| `get_usage` | Billing-period usage counters | — |
| `get_property_gsc_queries` | Top Search Console queries | `property_id`, `days`, `limit` |
| `get_property_gsc_pages` | Top Search Console landing pages | `property_id`, `days`, `limit` |
| `get_organization_analytics` | Portfolio analytics (SEO, GSC, GA4, GEO) | `days` (7/28/90), `property_id` |
| `get_property_geo_settings` | AI visibility settings, brand mention queries | `property_id` |
| `get_property_backlinks_workspace` | Backlink portfolio summary | `property_id` |
| `get_property_backlink_graph` | Referring-domain link graph | `property_id` |
| `get_org_portfolio_backlink_graph` | Agency portfolio backlink graph | — |

## Write tools

| Tool | Description | Key parameters |
|------|-------------|----------------|
| `trigger_property_scan` | Queue SEO + GEO site scan | `property_id` |
| `trigger_property_crawl` | Queue full site crawl | `property_id`, `max_pages`, `max_depth` |
| `update_property_geo_settings` | Update brand mention schedule/queries | `property_id`, `scheduled_brand_mentions_enabled`, `brand_mention_queries` |
| `update_issue_task` | Assign issue or set due date | `property_id`, `issue_key`, `assigned_to_user_id`, `due_at` |
| `trigger_brand_mention_probe` | Queue AI brand mention probe | `property_id`, `query`, `brand_name` |

## Issue filters

`list_property_issues`:

- `status`: `open`, `fixed`, `ignored`, `all`
- `issue_kind`: `seo`, `geo`, `all`

## Job polling

After `trigger_property_scan`, `trigger_property_crawl`, or `trigger_brand_mention_probe`:

1. Note the returned job ID
2. Call `get_job` until status is terminal (completed/failed)
3. Re-fetch issues or property data as needed
