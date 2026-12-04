<p align="center">
  <a href="https://www.upti.my/?utm_source=github&utm_medium=org_profile&utm_campaign=logo">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://www.upti.my/brand/uptimy-logo-white.svg">
      <img src="https://www.upti.my/brand/uptimy-logo.svg" alt="Uptimy" height="56">
    </picture>
  </a>
</p>

<h3 align="center">Uptime monitoring, cron heartbeats, on-call, and status pages</h3>

<p align="center">
  Multi-region healthchecks, private-network checks, incident workflows, and customer status pages.
</p>

<p align="center">
  <a href="https://www.upti.my/?utm_source=github&utm_medium=org_profile&utm_campaign=nav">Website</a> ·
  <a href="https://app.upti.my/?utm_source=github&utm_medium=org_profile&utm_campaign=nav">Start free</a> ·
  <a href="https://www.upti.my/docs?utm_source=github&utm_medium=org_profile&utm_campaign=nav">Docs</a> ·
  <a href="https://www.upti.my/blog?utm_source=github&utm_medium=org_profile&utm_campaign=nav">Blog</a> ·
  <a href="https://status.upti.my/?utm_source=github&utm_medium=org_profile&utm_campaign=nav">Status</a>
</p>

---

Most monitoring tells you whether your homepage returns `200`. **Uptimy** watches what actually breaks: APIs, cron jobs, multi-step job chains, webhooks, browser flows, and private services behind your firewall. When something fails, it routes the alert to the on-call owner, opens the incident with full evidence, and updates your status page.

## What you can do with Uptimy

| | |
|---|---|
| 🌐 **[Uptime monitoring](https://www.upti.my/uptime-monitoring?utm_source=github&utm_medium=org_profile)** | HTTP(S), SSL, DNS, TCP, gRPC, GraphQL, and MCP checks from up to 6 global regions |
| 🔌 **[API & browser monitoring](https://www.upti.my/api-monitoring?utm_source=github&utm_medium=org_profile)** | Assert status codes, headers, response bodies, latency, multi-step API chains, and Playwright flows |
| ⏰ **[Cron & heartbeat monitoring](https://www.upti.my/api-monitoring/cron-jobs?utm_source=github&utm_medium=org_profile)** | Get alerted when a scheduled job, backup, or worker stops checking in |
| 🔁 **[Job chains](https://www.upti.my/workflow-monitoring?utm_source=github&utm_medium=org_profile)** | Track multi-step background jobs with `?stepKey=` pings, step order, and query or `X-` header assertions |
| 📨 **[Webhook monitoring](https://www.upti.my/webhook-monitoring?utm_source=github&utm_medium=org_profile)** | Track webhook delivery cadence and post-200 handler stages via Heartbeat pings |
| 🚨 **[Incident management](https://www.upti.my/incident-management?utm_source=github&utm_medium=org_profile)** | Confirmed failures open incidents with evidence, timelines, and AI Handover briefs |
| 📣 **[Alert routing & workflows](https://www.upti.my/alert-routing?utm_source=github&utm_medium=org_profile)** | On-call schedules, escalation delays, multi-channel alerts, and Railway, Render, or Vercel self-healing |
| 📊 **[Status pages](https://www.upti.my/status-pages?utm_source=github&utm_medium=org_profile)** | Public or private status pages that update automatically from your monitors |

<p align="center">
  <a href="https://www.upti.my/status-pages?utm_source=github&utm_medium=org_profile&utm_campaign=screenshot">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://www.upti.my/status-page-healthy-dark.webp">
      <img src="https://www.upti.my/status-page-healthy-light.webp" alt="Uptimy status page showing all systems operational" width="720">
    </picture>
  </a>
</p>

## Is it down?

Live status for 25 developer services (GitHub, AWS, Cloudflare, Vercel, OpenAI, Stripe and more) from our own checks, independent of each vendor's status page. [Browse the status hub →](https://www.upti.my/status?utm_source=github&utm_medium=org_profile) Follow [@downtimy](https://x.com/downtimy) on X to hear when one goes down and recovers.

[![GitHub status](https://www.upti.my/status/github/badge.svg)](https://www.upti.my/status/github?utm_source=github&utm_medium=org_profile)
[![Vercel status](https://www.upti.my/status/vercel/badge.svg)](https://www.upti.my/status/vercel?utm_source=github&utm_medium=org_profile)
[![Cloudflare status](https://www.upti.my/status/cloudflare/badge.svg)](https://www.upti.my/status/cloudflare?utm_source=github&utm_medium=org_profile)
[![OpenAI status](https://www.upti.my/status/openai/badge.svg)](https://www.upti.my/status/openai?utm_source=github&utm_medium=org_profile)
[![Stripe status](https://www.upti.my/status/stripe/badge.svg)](https://www.upti.my/status/stripe?utm_source=github&utm_medium=org_profile)

## Open source

| Repository | |
|---|---|
| **[agent](https://github.com/uptimy/agent)** | Self-hosted uptime monitoring in one binary: websites, APIs, databases, cron jobs and Kubernetes, with a status page and alerts. An Uptime Kuma alternative that imports its monitors. |
| **[uptimyctl](https://github.com/uptimy/uptimyctl)** | Uptimy from your terminal: monitors, cron jobs, incidents, status pages, alerts and reports, or a whole workspace as one file your coding agent edits. |
| **[mcp](https://github.com/uptimy/mcp)** | Uptimy in your AI assistant: ask what's down, run incidents and set up monitoring from Claude, ChatGPT or Cursor. |
| **[public-services](https://github.com/uptimy/public-services)** | The checks behind [Is it down?](https://www.upti.my/status?utm_source=github&utm_medium=org_profile): what we measure for GitHub, AWS, Stripe and others, one JSON file each. Add a service or a check we're missing. |

All four are Apache-2.0 and welcome contributions: each has a contributing guide, and questions go to [Discord](https://www.upti.my/discord).

```bash
go install github.com/uptimy/uptimyctl@latest
uptimyctl auth login
uptimyctl export -f uptimy.yaml   # your workspace as a file
```

📖 [CLI docs](https://www.upti.my/docs/cli?utm_source=github&utm_medium=org_profile) · 🤖 [Connect an AI assistant](https://www.upti.my/docs/mcp?utm_source=github&utm_medium=org_profile) · 🏠 [Self-host the agent](https://github.com/uptimy/agent#install)

## More on GitHub

| Repository | |
|---|---|
| **[uptimy](https://github.com/uptimy/uptimy)** | Product releases and live status badges. Watch releases to hear about every launch. |
| **[feedback](https://github.com/uptimy/feedback)** | Bug reports and feature requests for Uptimy. |

## Guides

- [How to monitor a Railway app](https://www.upti.my/blog/how-to-monitor-railway-app?utm_source=github&utm_medium=org_profile)
- [Vercel cron job monitoring](https://www.upti.my/blog/vercel-cron-job-monitoring?utm_source=github&utm_medium=org_profile)
- [Render app monitoring](https://www.upti.my/blog/render-app-monitoring?utm_source=github&utm_medium=org_profile)
- [Uptime Kuma: hosted vs self-hosted](https://www.upti.my/blog/uptime-kuma-hosted-vs-self-hosted?utm_source=github&utm_medium=org_profile)

## Get in touch

🎧 [Discord community](https://www.upti.my/discord) · 𝕏 [@downtimy](https://x.com/downtimy) · 🐛 [Bugs & feature requests](https://github.com/uptimy/feedback) · ✉️ [support@upti.my](mailto:support@upti.my) · 🆓 [Start free, no credit card needed](https://app.upti.my/?utm_source=github&utm_medium=org_profile&utm_campaign=footer)
