---
name: cross-platform
description: Build a unified cross-platform marketing dashboard showing total spend, performance by channel, blended ROAS, and key insights across all connected platforms. The most powerful ADUP skill.
---

# Cross-Platform Marketing Dashboard

## When to use
- "Full marketing overview"
- "Total spend across all channels"  
- "Which channel has the best ROI?"
- "Monthly marketing report"
- "Compare Facebook vs Google"

## Pre-flight
1. Call `list_shops` to get brands + `connected_platforms`
2. Call `set_active_shop(shop_slug="<slug>")` — **required for tool discovery**: an agency key only sees the 6 virtual tools until a shop is active
3. Pass `shop_slug="<slug>"` on EVERY data call below. If you build this dashboard for more than one brand, pass each brand's own slug per call inside the loop — `set_active_shop` sets ONE ambient shop per API key and concurrent runs race
4. Use a consistent date range for ALL calls
5. Collect all data before formatting output
6. Call connector tools directly by name (`<platform>__<tool>`, `list_shops`). A tool search that finds no matching deferred tools only means the tools are already loaded or named differently, never that the connector dropped. Report the connector as disconnected only after a real connector call such as `list_shops` fails, and quote that error. **Sign-in needed:** if no adup tools are available (no `list_shops`, no `<platform>__` tools) or a call fails with an authentication error (`-32001` authentication required, `invalid_token`, "requires authentication", "needs authentication"), the adup connector is not signed in on this machine. Say that plainly, tell the user to sign in (Claude Code: `/mcp` → adup → Authenticate; terminal: `claude mcp login plugin:adup:adup`, with `--no-browser` on a machine without a browser; machines that cannot sign in: the automation connector; full steps: `/adup:setup`), and stop instead of reporting empty data, a disconnect or a generic failure. **Platforms per brand:** call a platform for a brand only when it is in that brand's `connected_platforms` from `list_shops`; a "not connected for brand" answer means skip that platform for that brand and name it in the report, never fail the run.

## Call sequence

All platform tools are namespaced `platform__tool` on the aggregated `adup` connector.

### 1. Paid platforms (call for each connected platform)

```
# Facebook (if connected)
facebook__get_campaign_performance_metrics(time_range={"since": "YYYY-MM-DD", "until": "YYYY-MM-DD"}, shop_slug="<slug>")

# Google Ads (if connected)
google_ads__get_google_ads_account_currency(shop_slug="<slug>")
google_ads__get_google_ads_campaign_performance(start_date="YYYY-MM-DD", end_date="YYYY-MM-DD", shop_slug="<slug>")

# LinkedIn Ads (if connected)
linkedin__get_ad_analytics(shop_slug="<slug>", ...)

# TikTok Ads (if connected) — all campaigns when campaign_ids is left out
tiktok__get_tiktok_campaign_reports(start_date="YYYY-MM-DD", end_date="YYYY-MM-DD", shop_slug="<slug>")

# Snapchat Ads (if connected)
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

### 2. Analytics (if GA4 connected)
```
ga4__get_ecommerce_performance(user_prompt="revenue by source", time_range={"since": {"year": YYYY, "month": M, "day": D}, "until": {"year": YYYY, "month": M, "day": D}}, format_type="table", shop_slug="<slug>")
ga4__get_user_acquisition(user_prompt="sessions by channel", time_range={"since": {"year": YYYY, "month": M, "day": D}, "until": {"year": YYYY, "month": M, "day": D}}, shop_slug="<slug>")
```

### 3. Assemble and cross-reference
- Sum total spend across all platforms
- Match GA4 channel names to ad platforms (google/cpc = Google Ads, facebook/cpc = Facebook)
- Calculate blended ROAS: total GA4 paid revenue / total ad spend

## Output format

```
## Marketing Dashboard — [Shop] | [Date Range]

### Investment
| Platform | Spend | Share |
|----------|-------|-------|
| Google Ads | €7,241 | 44% |
| Facebook Ads | €6,339 | 38% |
| LinkedIn Ads | €1,742 | 11% |
| Snapchat Ads | €1,180 | 7% |
| **Total** | **€16,502** | **100%** |

### Performance by Platform
| Platform | Spend | Conv./Leads | CPA/CPL | ROAS |
|----------|-------|-------------|---------|------|
| Google Ads | €7,241 | 597 | €12.13 | 4.2x |
| Facebook Ads | €6,339 | 187 | €33.90 | 3.1x |
| LinkedIn Ads | €1,742 | 28 leads | €62.21 | — |
| Snapchat Ads | €1,180 | 41 | €28.78 | 2.2x |

### GA4 Revenue Attribution
| Channel | Revenue | ROAS |
|---------|---------|------|
| google / cpc | €30,430 | 4.2x |
| facebook / cpc | €19,680 | 3.1x |

**Blended paid ROAS**: 3.0x | **Total paid revenue**: €50,110

### Key Insights
1. Google Ads leads on ROAS (4.2x) — highest ROI channel, scale budget here
2. Facebook ROAS declining (was 3.8x last month) — check for creative fatigue
3. LinkedIn CPL €62 is below the €80 B2B benchmark — efficient

### Recommendations
| Priority | Action |
|----------|--------|
| High | Increase Google Ads budget (4.2x ROAS, room to scale) |
| High | Refresh Facebook creatives (ROAS declining) |
| Medium | Review LinkedIn pipeline in HubSpot |
```

## Attribution disclaimer (always include)

"Attribution note: Platform-reported conversions use different windows (Facebook: 7-day click + 1-day view; Google: last-click 30-day). GA4 uses last-click session attribution. These will not sum — GA4 revenue is the most conservative baseline."
