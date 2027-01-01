# Awesome-IT-Alerting-Incident-Notification

## Top IT Alerting & Incident Notification Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Alert Routing, On-Call Escalation & Self-Hosted Paging Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **IT Alerting & Incident Notification**. These tools sit between monitoring systems and responders—deduplicating alerts, applying escalation policies, and waking the right person through the right channel—so incidents are acknowledged and resolved before customers notice.

**Examples** include PagerDuty, Rootly, incident.io, Squadcast, xMatters, BigPanda, Moogsoft, Better Stack, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine but fragmented open-source presence**, shaped heavily by recent archival and acquisition events. **Grafana OnCall OSS** was the most complete open-source on-call platform, but its repository was **archived on March 24, 2026**—existing deployments still run, but Cloud Connection features (SMS, phone, mobile push) ended [citation:16]. **Appwrite maintains a fork** with Discord integration and updated dependencies [citation:21]. **Keep** is an open-source alerting CLI positioned as a Prometheus Alertmanager alternative with GitHub Actions-like syntax [citation:15]. **Siren** provides rule templates and multi-tenant alerting over Cortex metrics [citation:3][citation:27]. **PagerLite** offers dead-simple self-hosted on-call for Laravel apps [citation:19]. The gap versus SaaS is **managed notification infrastructure and enterprise-scale reliability**—PagerDuty's 700+ integrations and battle-tested escalation, Rootly's Slack-native incident channels, and xMatters' two-way alerting are commercial capabilities that open-source tools approximate but do not fully replicate.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[PagerDuty](https://www.pagerduty.com/)**  
  **The long-standing leader in alerting, escalation, and on-call paging**—battle-tested reliability, 700+ integrations, and mature event intelligence [citation:1][citation:6]. **Strengths**: wakes the right person fast with the right alert context; deep ecosystem across observability, CI/CD, and ticketing [citation:11]. **Critical weaknesses**: annual price increases in the **10–15% range**; support quality has **visibly declined for non-enterprise tiers**; coordination features feel **bolted on rather than built in** [citation:11]. **Best for**: large organizations needing reliable notification and routing at scale—accepting high TCO and a legacy enterprise feel [citation:1][citation:11].

- **[Rootly](https://rootly.com/)**  
  **Slack-, Google Chat-, and Microsoft Teams-native incident management**—automatically spins up incident channels, assigns roles, drives workflows by severity, and builds the incident timeline as events unfold [citation:1][citation:6]. **AI assists with summaries** and related-incident correlation [citation:1]. **Positioning**: best overall for enterprise-grade incident management with deep automation and AI; avoids re-platforming pain as teams scale [citation:1][citation:6]. **Best for**: engineering, SRE, and platform teams wanting incident response embedded in chat with minimal process overhead [citation:1].

- **[incident.io](https://incident.io/)**  
  **Slack-first platform with tight chat-driven opinionated workflow** and automated post-incident reviews [citation:1]. **Full incident lifecycle runs in Slack via slash commands**—not just notifications [citation:11]. **On-call is a paid add-on**: **$10/user/month on Team annual** or **$12 monthly**; **$20/user/month on Pro** [citation:11]. **AI SRE** analyzes observability data, correlates deployments with error spikes, and generates environment-specific fix recommendations [citation:11]. **SOC 2 Type II certified and GDPR compliant** [citation:11]. **Best for**: engineering-led startup teams managing incidents primarily in Slack with structured retrospectives and minimal setup [citation:1][citation:11].

- **[Squadcast](https://www.squadcast.com/)**  
  **Alerting, on-call, runbooks, and SRE-oriented reliability workflows** at an **accessible price point**—estimated **~$15–25/user/month** [citation:1][citation:11]. **Status page included** [citation:11]. **Best for**: small and mid-sized teams wanting structured response without enterprise pricing [citation:1].

- **[Opsgenie (Atlassian)](https://www.atlassian.com/software/opsgenie)**  
  **Flexible alerting, on-call scheduling, and escalation** with tight Atlassian/Jira integration [citation:1][citation:11]. **Critical 2026 caveat**: **Atlassian is sunsetting Opsgenie**—new sales stopped **June 4, 2025**; **end of life April 5, 2027** [citation:1][citation:11]. **Migration path is not clearly communicated** [citation:11]. **Best for**: teams already on Atlassian needing a migration target—**do not adopt for new deployments** [citation:1].

- **[xMatters](https://www.xmatters.com/)**  
  **Two-way alerting with workflow automation**—responders can acknowledge, escalate, or run a response **from the message itself**, shortening MTTA in a way one-way pages cannot [citation:30]. **Pricing**: **from $16/user/month**; **free plan available up to 5 users** [citation:20][citation:25][citation:30]. **User rating**: **4.62/5 from 257 ratings** [citation:25]. **Weaknesses**: search function and schedule setup can be confusing; limited customization for individual alert preferences [citation:20]. **Best for**: teams wanting actionable alerts with workflow automation and a free tier for small teams [citation:20][citation:30].

- **[BigPanda](https://www.bigpanda.io/)**  
  **AI-driven alert correlation at enterprise scale**—sits on top of monitoring tools and correlates raw alerts into a smaller number of real incidents [citation:30]. **KPI story**: headline number is **how many alerts it removed**, plus MTTR and alert volume reporting [citation:30]. **User rating**: **4.82/5 from 72 ratings** [citation:25]. **Critical limitations**: **quote-only enterprise pricing**; **overkill for small teams**; needs a mature monitoring stack to pay off [citation:30]. **Best for**: organizations drowning in alert noise from dozens of monitoring tools—a team with one or two alert sources will not see the value [citation:30].

- **[Moogsoft (Dell)](https://www.moogsoft.com/)**  
  **AIOps noise reduction for large estates**—groups related alerts into a single **Situation Room**, cutting alert volume and reporting on noise reduction and MTTR [citation:30]. **Acquired by Dell Technologies in 2023**—now sits in Dell's AIOps portfolio; **check the Dell roadmap during evaluation** [citation:30]. **Critical limitations**: **quote-only pricing**; **overkill for small teams**; a single-source team does not need AIOps correlation [citation:30]. **Best for**: large estates with many monitoring sources and a real noise problem [citation:30].

- **[Better Stack](https://betterstack.com/)**  
  **Uptime monitoring with incident management and on-call**—tightly integrated with its monitoring platform [citation:1]. **Best for**: teams wanting alerting and on-call bundled with uptime monitoring—accepting that it is not a standalone alerting platform.

## Open-Source GitHub Projects

- **[Keep](https://github.com/keephq/keep)**  
  **Open-source alerting CLI alternative to Prometheus Alertmanager or Grafana Alerts—for all observability tools** [citation:15]. **Key advantages**: **simple, intuitive GitHub Actions-like syntax**; **declarative alerting** managed and versioned in source control; **alerts from multiple data sources** for added context; **freedom from vendor lock-in** [citation:15]. **Problem it solves**: engineering teams average **more than five tools** that generate alerts; proprietary vendor alerting locks you in; vendors require sending all your data when you only want simple alerting [citation:15]. **Best for**: teams wanting declarative, vendor-neutral alerting across multiple observability tools—accepting that it is an alerting CLI, not a full incident management platform [citation:15].

- **[Siren](https://github.com/goto/siren)**  
  **Alerting on metrics using Cortex metrics in a DIY configuration**—define templates with Go templates, create/edit/enable/disable Prometheus rules on demand, manage bulk rules via YAML files [citation:3][citation:27]. **Key features**: **rule templates** with configurable thresholds; **subscriptions** with matching conditions; **multi-tenancy** by default; **DIY interface** with soft-delete; **receivers** for Slack, PagerDuty, email; **alert history** for audit purposes [citation:3][citation:27]. **Best for**: teams wanting DIY alerting over Cortex metrics with template reuse and multi-tenancy—accepting that it is a rule-management layer, not a full on-call platform [citation:3].

- **[PagerLite](https://github.com/pagerlite/laravel)**  
  **Dead-simple, self-hosted on-call and paging system for Laravel**—"in the spirit of Horizon and Telescope" [citation:19]. **Features**: **drag-and-drop day-based on-call calendar**; **escalation chain** with configurable timeout (default 5 minutes); **acknowledge & resolve** from dashboard with per-incident timeline; **member insights** (on-call history, days on call, incidents paged for); **embeddable read-only calendar** via secret link; **email notifications** through your app's existing mail configuration [citation:19]. **Requirements**: PHP 8.4+, Laravel 12, **real queue driver** (database/redis)—escalation relies on delayed jobs, which the `sync` driver does not honor [citation:19]. **Best for**: Laravel applications wanting embedded on-call scheduling and escalation without a separate SaaS vendor—accepting email-only notifications [citation:19].

- **[Appwrite's Grafana OnCall Fork](https://github.com/appwrite/grafana-oncall)**  
  **Fork of archived Grafana OnCall OSS**—maintained by Appwrite for its own use [citation:21]. **What's different**: **Discord integration** (alert groups as cards with working buttons, forum channels get a post per alert group, routes choose channel and severity, escalation can mention a Discord role); **SMS through MSG91** alongside Twilio, Zvonok, Exotel; runs on **Grafana 13.2 and React 19** (upstream plugin crashes on mount there); **Django 5.2 LTS** (upstream on 4.2, whose extended support ended) [citation:21]. **Critical caveats**: **no support and no roadmap**; plugin is **unsigned** (requires `GF_PLUGINS_ALLOW_LOADING_UNSIGNED_PLUGINS`); **mobile app does not work** (relied on Grafana Cloud's push relay) [citation:21]. **Best for**: teams already on Grafana OnCall OSS wanting to continue with updated dependencies and Discord integration—accepting no vendor support [citation:21].

- **[reliability-kit](https://pypi.org/project/reliability-kit/)**  
  **Your SRE program in a weekend**—SLOs, on-call, incidents, and AI triage all from **one YAML file** [citation:9]. **MIT licensed, no signup, no SaaS, no dependencies** [citation:9]. **Commands**: `rk init` (create kit directory), `rk generate --check` (render templates), `rk alerts` (score alerts as keep/downgrade/kill + pages-per-week summary), `rk export` (write decisions as PrometheusRule/Datadog/Kibana manifests), `rk report` (monthly reliability report) [citation:9]. **AI layer**: agents gather context, humans decide—triage agent has logs, dashboards, and recent deploys ready before the bridge opens; **read-only by default** [citation:9]. **Best for**: teams wanting a structured SRE program with alert auditing and AI-assisted triage—accepting that it is a kit/tooling, not a hosted paging service [citation:9].

### Additional Strong Open-Source Options

- **repoduty** — Open-source incident management and on-call for repos, pipelines, and services—one tile per service, automatic P1/P3 incidents, on-call rotations, escalation, and an Events API with **no per-seat fees** [citation:4]. **Status**: alpha (0.1.0)—incident engine, portal, auth, and Events API tested; Teams/Slack/email notifications implemented but not verified against real channels [citation:4]. **Best for**: teams wanting seat-free self-hosted incident management for CI/CD pipelines—accepting alpha maturity [citation:4].
- **OncallKit** — Open-source on-call scheduling and management platform for SRE and security teams—flexible multi-layer rotations, escalation policies, multi-channel notifications (Slack, Teams, Email, SMS, Phone), alert integrations (Prometheus, Datadog, Grafana, webhooks), real-time dashboard, calendar sync [citation:24]. **Best for**: teams wanting a self-hosted on-call platform with broad integration support—accepting that it is a newer project [citation:24].
- **Onotify** — Drop-in replacement for Prometheus Alertmanager with **serverless architecture**—first-party user authentication, shareable links to alerts, pagination, complete event history, native comments and acknowledgements that **synchronize with downstream alert providers** (acknowledge in PagerDuty and it reflects in Onotify) [citation:5]. **Best for**: teams frustrated with Alertmanager's lack of authentication, history, and acknowledgements—accepting that it is a newer project from Cloudflare/DuckDuckGo engineers [citation:5].

**Frameworks for building custom systems**: For **declarative, vendor-neutral alerting across multiple tools**, **Keep** provides GitHub Actions-like syntax with source-control versioning—accepting that it is an alerting CLI, not a full incident platform [citation:15]. For **DIY alerting over Cortex metrics with template reuse**, **Siren** provides rule templates, multi-tenancy, and alert history [citation:3]. For **embedded on-call in Laravel applications**, **PagerLite** provides drag-and-drop calendars and escalation chains—accepting email-only notifications [citation:19]. For **teams already on Grafana OnCall OSS**, **Appwrite's fork** provides Discord integration and updated dependencies—accepting no vendor support [citation:21]. For **a structured SRE program with alert auditing**, **reliability-kit** provides SLOs, on-call templates, and AI-assisted triage from one YAML file [citation:9]. **No open-source project matches PagerDuty's 700+ integrations and battle-tested escalation reliability** or **Rootly's Slack-native incident channel automation**—those are commercial platform capabilities [citation:1][citation:11].

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Alerting vs. incident management vs. AIOps are distinct layers**: **PagerDuty**, **Squadcast**, and **xMatters** are **alerting and on-call platforms**—they route alerts and wake responders [citation:1][citation:30]. **Rootly** and **incident.io** are **incident management platforms**—they coordinate response, assign roles, and automate postmortems [citation:1][citation:6]. **BigPanda** and **Moogsoft** are **AIOps platforms**—they correlate alerts to reduce noise before responders see them [citation:30]. These solve different problems and are often combined.
- **Opsgenie is reaching end of life**: New sales stopped **June 4, 2025**; **end of life April 5, 2027** [citation:1][citation:11]. **Migration path is not clearly communicated** by Atlassian [citation:11]. Treat migration as a planned project, not a last-minute scramble [citation:6].
- **Grafana OnCall OSS is archived**: The repository was **archived on March 24, 2026**—read-only, no new features [citation:16]. **Cloud Connection features ended**: mobile push notifications, SMS, and phone calls that relied on Grafana Cloud no longer function [citation:16]. **Appwrite's fork** is maintained for its own use with **no support and no roadmap** [citation:21].
- **PagerDuty's cost and complexity are common drivers for evaluating alternatives**: Annual price increases in the **10–15% range**; support quality has **visibly declined for non-enterprise tiers**; coordination features feel **bolted on** [citation:11]. Teams leave mainly over cost and complexity—**Rootly**, **incident.io**, and **Grafana IRM** are common landing spots [citation:6].
- **incident.io's on-call is a paid add-on**: **$10/user/month on Team annual** or **$12 monthly**; **$20/user/month on Pro** [citation:11]. At PagerDuty, on-call is bundled but the overall contract cost runs significantly higher—**neither is "free"** [citation:11].
- **BigPanda and Moogsoft are overkill for small teams**: BigPanda fits organizations drowning in alert noise from dozens of monitoring tools—a team with one or two alert sources will not see the value [citation:30]. Moogsoft is for large estates with many monitoring sources—a single-source team does not need AIOps correlation [citation:30]. **Moogsoft was acquired by Dell in 2023**—check the roadmap during evaluation [citation:30].
- **Keep solves a specific problem**: Engineering teams average **more than five tools** that generate alerts; proprietary vendor alerting locks you in; vendors require sending all your data when you only want simple alerting [citation:15]. It is an **alerting CLI**, not a full incident management platform [citation:15].

---

**Made for SREs, platform engineers, and operations leaders evaluating IT alerting and incident notification infrastructure.**  
Let's make alerting choices more open, layer-aware, and honestly scoped.
