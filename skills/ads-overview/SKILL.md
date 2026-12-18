---
name: ads-overview
description: Get a quick cross-platform advertising overview. Shows total spend, performance by platform, and top-level insights across all connected ad platforms for the active shop.
---

# Advertising Overview

Pull a quick overview of all connected advertising platforms for the active shop.

## Pre-flight

1. Call `list_shops` to see brands + `connected_platforms`. If the shop is an agency account and no client has been specified, ask which client.
2. Call `set_active_shop(shop_slug="<slug>")` — **required for tool discovery**: an agency key only sees the 6 virtual tools until a shop is active.
3. Pass `shop_slug="<slug>"` on every data call below — the ambient active shop is per-API-key and races across concurrent runs.
4. Call connector tools directly by name (`<platform>__<tool>`, `list_shops`). A tool search that finds no matching deferred tools only means the tools are already loaded or named differently, never that the connector dropped. Report the connector as disconnected only after a real connector call such as `list_shops` fails, and quote that error. **Sign-in needed:** if no adup tools are available (no `list_shops`, no `<platform>__` tools) or a call fails with an authentication error (`-32001` authentication required, `invalid_token`, "requires authentication", "needs authentication"), the adup connector is not signed in on this machine. Say that plainly, tell the user to sign in (Claude Code: `/mcp` → adup → Authenticate; terminal: `claude mcp login plugin:adup:adup`, with `--no-browser` on a machine without a browser; machines that cannot sign in: the automation connector; full steps: `/adup:setup`), and stop instead of reporting empty data, a disconnect or a generic failure. **Platforms per brand:** call a platform for a brand only when it is in that brand's `connected_platforms` from `list_shops`; a "not connected for brand" answer means skip that platform for that brand and name it in the report, never fail the run.

If no date range given, default to last 30 days and state this.

## Tool call sequence

Call performance tools for each connected platform (check `connected_platforms` from `list_shops`). All platform tools are namespaced `platform__tool` on the aggregated `adup` connector:

**If Facebook Ads connected:**
```
facebook__get_campaign_performance_metrics(shop_slug="<slug>", time_range={"since": "YYYY-MM-DD", "until": "YYYY-MM-DD"})
```

**If Google Ads connected:**
```
google_ads__get_google_ads_account_currency(shop_slug="<slug>")
google_ads__get_google_ads_campaign_performance(shop_slug="<slug>", start_date="YYYY-MM-DD", end_date="YYYY-MM-DD")
```
Note: Google Ads returns costs in micros — divide by 1,000,000 for actual values.

**If LinkedIn Ads connected:**
```
linkedin__get_ad_analytics(shop_slug="<slug>", ...)
```
LinkedIn Ads IS available via MCP under the `linkedin__` prefix. Use its analytics tools for spend, clicks, CTR, and leads/CPL.

**If TikTok Ads connected:**
```
tiktok__get_tiktok_campaign_reports(
  shop_slug="<slug>",
  start_date="<YYYY-MM-DD>",   # required
  end_date="<YYYY-MM-DD>"      # required
)
```
TikTok Ads IS available via MCP under the `tiktok__` prefix. Without `campaign_ids` the report covers every campaign of the advertiser; pass `campaign_ids=[...]` (from `tiktok__get_tiktok_campaigns`) only to narrow it.

**If Snapchat Ads connected:**
```
snapchat__get_snapchat_campaigns(shop_slug="<slug>")
# then, per campaign from the list above (stats are per entity — there is no account-wide call):
snapchat__get_snapchat_stats(
  shop_slug="<slug>",
  entity_type="campaign",
  entity_id="<campaign id>",
  granularity="TOTAL",
  start_time="<YYYY-MM-DD>T00:00:00.000<+HH:MM>",   # ISO-8601 with the ad account's UTC offset
  end_time="<YYYY-MM-DD>T00:00:00.000<+HH:MM>",
  fields=["impressions", "swipes", "spend", "conversion_purchases", "conversion_purchases_value"]
)
```
Snapchat Ads IS available via MCP under the `snapchat__` prefix. Sum the campaigns for the platform row. `spend` comes back in currency units (already converted from micros); `swipes` are Snapchat's clicks. Leave `fields` out to get the default set (impressions, swipes, spend, video_views); conversion fields only return data when the Snap Pixel or Conversions API is set up — show "—" when they are missing. Times must start on a day boundary in the ad account's timezone; if Snapchat rejects the offset, retry with the offset it names. Skip campaigns that had no delivery in the period.

**If Shopify connected:**
```
shopify__get_sales_summary(shop_slug="<slug>", start="YYYY-MM-DD", end="YYYY-MM-DD")
```
Shopify is the store, not an ad platform: it gives the revenue and order count for the period, the base for blended ROAS (store revenue ÷ total ad spend across all platforms). Use its net revenue and say so; test and cancelled orders are already excluded. Keep the range to 90 days or less.

## Output format

```
## Advertising Overview — [Shop] | [Date Range]

| Platform | Spend | Clicks | CPC | Conversions | CPA/CPL | ROAS |
|----------|-------|--------|-----|-------------|---------|------|
| Google Ads | €7,241 | 7,680 | €0.94 | 597 | €12.13 | 4.2x |
| Facebook Ads | €6,339 | 18,600 | €0.34 | 187 | €33.90 | 3.1x |
| LinkedIn Ads | €1,742 | 893 | €1.95 | 28 leads | €62.21 | — |
| TikTok Ads | €2,104 | 5,320 | €0.40 | 64 | €32.88 | 2.4x |
| Snapchat Ads | €1,180 | 3,940 (swipes) | €0.30 | 41 | €28.78 | 2.2x |

**Total spend**: €18,606

### Store (Shopify)
| Revenue (net) | Orders | AOV | Blended ROAS |
|---------------|--------|-----|--------------|
| €68,840 | 1,212 | €56.80 | 3.7x |

Blended ROAS = Shopify net revenue ÷ total ad spend. Without Shopify, show platform-reported ROAS only and say blended ROAS needs a connected store.

### Insights
- Google Ads delivers highest ROAS (4.2x) — consider increasing budget
- Facebook ROAS at 3.1x is above minimum threshold
- LinkedIn CPL €62 is efficient for B2B (benchmark: €80–200)
```

## Edge cases

- Google Ads micros: always divide `cost_micros` by 1,000,000
- Snapchat `spend` is already in currency units; budgets from `snapchat__get_snapchat_campaigns` (`*_micro`) still need dividing by 1,000,000
- Only rows for platforms in `connected_platforms` appear; name connected platforms that returned nothing
- ROAS only meaningful for e-commerce (SALES objective). For B2B/lead gen, use CPL instead
- If a platform has no data: "No [platform] data in this period — campaigns may be paused"
