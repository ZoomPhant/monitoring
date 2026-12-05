---
title: "Stop Flying Blind on Cloudflare Quotas: Native Time-Series Monitoring for Workers, DO, R2, AI & More"
subtitle: "Turn fragmented Cloudflare analytics into unified quota trends, cost forecasts, and proactive alerts—inside your own TSDB."
description: "Why Cloudflare developers struggle to track free-tier daily caps and paid-tier usage burn, and how ZoomPhant TSDB's native Platform Usage Add-on collects, graphs, and alerts on Workers, Durable Objects, R2, KV, D1, Workers AI, and Queues."
date: "2026-12-05"
author: "ZoomPhant Engineering"
authorRole: "Core Systems Team"
category: "Engineering"
tags: ["Cloudflare", "Workers", "Durable Objects", "Observability", "FinOps", "TSDB"]
readingTime: "6 min read"
featured: false
coverImage: "/blog-assets/cloudflare-resource-quota-monitoring/history_and_trends.jpg"
---
If you build on Cloudflare's developer platform, you have probably experienced the same recurring frustration: Cloudflare gives you a remarkably fast runtime and generous free/usage-based tiers, **but understanding your actual quota burn over time is surprisingly hard.**

In [our previous post](/blog/all-you-need-is-an-agent-first-tsdb/), we shared how a lightweight monitoring workload unexpectedly crossed **100% of its daily Durable Objects row-read quota** while Workers requests and R2 storage sat below 20%. We caught that bottleneck because our instance was already running ZoomPhant TSDB's native **Platform Usage Add-on**.

Since then, we realized this is not just a ZoomPhant problem—almost every Cloudflare developer runs into the same visibility gap:

- **Fragmented views:** Workers, Durable Objects, R2, KV, D1, Workers AI, and Queues each live in separate dashboard tabs with different units and time windows.
- **No unified quota-percentage trend:** Seeing "5.03M rows read" in isolation doesn't tell you whether you are at 5% or 100.7% of your daily Free cap—or how fast you are burning through your Paid monthly included allowance.
- **No proactive alerting:** Free-tier limits hit a hard wall; Paid-tier overages show up on your monthly invoice. Without threshold alerts on *rate of burn*, you only find out after traffic fails or a bill lands.
- **No queryable history for dashboards or agents:** Built-in UI charts aren't stored as queryable time-series metrics alongside your application telemetry.

To solve this cleanly, we built **native Cloudflare resource usage monitoring** directly into ZoomPhant TSDB.

---

## One Opt-In Collector, Full-Stack Cloudflare Visibility

Instead of deploying a separate exporter, cron server, or third-party SaaS agent, ZoomPhant TSDB includes a built-in **Platform Usage Add-on** that runs inside your instance's `ControlDO` scheduler and queries Cloudflare's GraphQL Analytics API on your chosen cadence (`5m`, `15m`, `30m`, `1h`, `6h`, or `24h`).

Every poll normalizes raw usage counters into **quota utilization percentages**, **estimated month-to-date cost** (on Paid plans), and **standard TSDB gauges** written to the `_system` tenant, alongside live summary cards for Compute, State Engine, and Object Store & Cache:

![Platform Usage Add-on overview showing active 1h schedule, auto-detected Free plan, and live Compute Runtime, State Engine, and Object Store & Cache quota cards](/blog-assets/cloudflare-resource-quota-monitoring/setting_and_overview.jpg)

### Choose Your Scope: One Deployment or Your Entire Account

Different teams need different levels of visibility, so the collector supports two monitoring scopes:

1. **TSDB Deployment Only (default):** Filters Compute (`Workers`) and Object Store (`R2`) metrics strictly to your TSDB Worker script and blocks bucket, giving you isolated telemetry for your observability stack.
2. **Entire Account:** Aggregates usage across **all** Workers, R2 buckets, KV namespaces, Durable Objects, Workers AI models, D1 databases, and Queues in your Cloudflare account—turning your free TSDB instance into a lightweight FinOps and quota hub for everything you run on Cloudflare.

### Pick Only the Resource Categories You Care About

Not every project uses every Cloudflare primitive. You can toggle individual resource categories on or off:

| Category | What Is Tracked |
|---|---|
| **Compute Runtime (Workers)** | Daily/monthly requests, error counts, and quota % |
| **State Engine (Durable Objects)** | Requests, rows read, rows written, storage bytes, and quota % |
| **Object Store (R2)** | Storage size, Class A/B operations, and quota % |
| **Key-Value Cache (KV)** | Daily/monthly reads, writes, and quota % |
| **AI Inference (Workers AI)** | Neurons consumed, inference requests, and daily quota % |
| **SQL Database (D1)** | Rows read/written, query volume, storage, and quota % |
| **Message Queues** | Billable message operations and quota % |

---

## Free Tier vs. Paid Tier: Auto-Detected and Cost-Aware

Quota math on Cloudflare changes completely depending on your plan:

- **Free Tier** enforces **daily hard caps** (for example, 100k Worker requests/day, 5M Durable Objects rows read/day, 100k rows written/day, 10k Workers AI neurons/day).
- **Paid Tier** shifts to **monthly included allowances** plus metered overage billing.

With an optional `Billing: Read` permission on your read-only Cloudflare API token, ZoomPhant TSDB **auto-detects your active plan** on every poll (with manual Free/Paid override whenever you want). On Paid plans, it also computes an **estimated month-to-date cost** and lets you set an optional **monthly USD budget** for cost alerts.

---

## From Summary Cards to Historical Trends & Alerts in One Click

Current-state cards tell you where you stand *right now*; time-series tell you where you are *heading*.

- **One-click drill-down:** Every usage card (Compute, State Engine, Object Store & Cache) includes a chart shortcut that opens the Query Explorer prefilled with the exact ZQL query for that subsystem and executes it immediately—or you can query every quota percentage across your stack at once with a wildcard:

```zql
{component="platform_usage"} | metrics platform_*_pct | max(value) every 1h by (metric)
```

![7-day historical Cloudflare quota percentage trends queried in 100ms using ZQL, showing daily sawtooth reset cycles across 14 resource series and the Add to Dashboard button](/blog-assets/cloudflare-resource-quota-monitoring/history_and_trends.jpg)

Notice how immediately readable the multi-day pattern becomes: you can see each resource's daily cumulative burn climbing smoothly and resetting at midnight, compare Workers, Durable Objects, KV, R2, D1, and AI side-by-side on one percentage scale, and spot any day trending steeper than normal.

- **Custom unified dashboards:** Click **Add to Dashboard** directly from any query result to pin your favorite Cloudflare quota charts, cost gauges, and application metrics onto a **single custom dashboard**—giving your team one unified FinOps and reliability view instead of jumping between Cloudflare tabs.
- **One-click default alerts:** Installing default alerts creates threshold rules tailored to your detected plan and selected resource categories—warning you when any resource approaches saturation *before* requests start failing.
- **Agent-ready out of the box:** Because platform usage is stored as native TSDB metrics, the same read-only TSDB token you hand to a coding agent lets it inspect both your app's behavior *and* your Cloudflare quota burn in one place.

---

## Secure and Zero-Waste by Design

We designed the collector around strict least-privilege and zero-idle-cost principles:

- **Disabled by default:** Zero background polls and zero quota consumed until you explicitly opt in and save a token.
- **Scoped read-only token, encrypted at rest:** Requires only `Account Analytics: Read` (and optional `Billing: Read`). The token is encrypted with AES-GCM using your instance secret and is never returned in API responses—only a short 4-character hint (`••••f9ec`) is shown in the UI.
- **Self-protecting schedule:** If a token is revoked or expires, polling automatically pauses with a clear error banner instead of retrying blindly, and self-heals its Durable Object alarm if a schedule ever drops.

---

## Quick Setup Guide: Creating Your Read-Only Cloudflare Token

You can create the scoped token in Cloudflare in under a minute without writing a custom policy from scratch:

1. Open the Cloudflare Dashboard → **My Profile → API Tokens → Create Token**.
2. Start from the **Read analytics & logs** template, which already includes `Account Analytics: Read`.

![Cloudflare Create Token screen highlighting the Read analytics & logs template](/blog-assets/cloudflare-resource-quota-monitoring/cf-token-template-read-analytics.png)

3. *(Optional, recommended)* Add **Account → Billing → Read** so ZoomPhant TSDB can automatically detect whether your account is on the Free or Paid plan (and track plan upgrades automatically).
4. Review the resulting **Permission policies**—only read-only analytics, logs, and billing scopes—and create the token.

![Resulting Cloudflare API token permission policies showing Account Analytics: Read and optional Billing: Read](/blog-assets/cloudflare-resource-quota-monitoring/cf-token-permission-policies.png)

5. In ZoomPhant TSDB, open **System → Platform Usage**, click **Configure & Enable**, paste the token, click **Verify Token**, choose **Entire Account** or **TSDB Deployment Only**, and pick the resource categories you want to track.

---

## Try It Today

If you already run ZoomPhant TSDB, you can enable the Platform Usage Add-on right from the **System** tab with zero extra infrastructure.

If you don't have an instance yet, you can deploy ZoomPhant TSDB into your own Cloudflare account in under a minute and start tracking your full-stack Cloudflare quota trends before your next spike catches you by surprise.
