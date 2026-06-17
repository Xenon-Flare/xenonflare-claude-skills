# XenonFlare MCP — example prompts

Each example lists a user request and the recommended tool sequence.

## Portfolio snapshot

**User:** "How is my SEO portfolio doing this month?"

1. `get_organization`
2. `list_properties` with `include=lastScan`
3. `get_organization_analytics` with `days=28`

Summarize: property count, average/median scores, sites below threshold, GSC trend if available.

## Site audit

**User:** "Audit example.com and list the worst issues."

1. `list_properties` → resolve `property_id` for example.com
2. `get_property` with `include=lastScan,gsc`
3. `list_property_issues` with `status=open`, `issue_kind=all`, `limit=50`

Group issues by severity; highlight quick wins (meta, canonicals, broken links) vs structural (GEO, schema).

## GEO / AI visibility

**User:** "Is our brand showing up in AI answers?"

1. `list_properties` → resolve property
2. `get_property_geo_settings`
3. `list_property_issues` with `issue_kind=geo`
4. Optional: `trigger_brand_mention_probe` after user confirms

## Search Console

**User:** "Top queries for my blog in the last 28 days."

1. `list_properties` → resolve property
2. `get_property_gsc_queries` with `days=28`, `limit=25`

If empty, check whether GSC is connected before retrying.

## Queue fresh scan

**User:** "Run a new scan on example.com."

1. Confirm with user (write action)
2. `list_properties` → `property_id`
3. `trigger_property_scan`
4. Poll `get_job` until done
5. `list_property_issues` with `status=open`

## Rate limit check

**User:** "Can we run scans on all five sites today?"

1. `get_usage`
2. `get_rate_limits`
3. `list_properties`

Compare remaining write budget to requested scans; advise if throttling is likely.

## Agency backlinks

**User:** "Show backlink overlap across client sites."

1. `get_organization` — confirm Agency features if needed
2. `get_org_portfolio_backlink_graph`
3. Per-site detail: `get_property_backlinks_workspace` for outliers
