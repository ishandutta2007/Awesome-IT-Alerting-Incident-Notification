<p align="center">
  <img src="assets/banner.svg" alt="Awesome IT Alerting & Incident Notification — Curated SaaS & Open-Source On-Call Platforms" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚨 Awesome IT Alerting & Incident Notification

## 🧭 Top IT Alerting, On-Call & Incident Notification Ecosystem

**Curated List of SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Alert Routing, On-Call Escalation, AIOps Noise Reduction & Self-Hosted Paging Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **IT Alerting & Incident Notification**. These tools sit between monitoring systems and responders—deduplicating alerts, applying escalation policies, and waking the right person through the right channel—so incidents are acknowledged and resolved before customers notice.

**Examples** include PagerDuty, Rootly, incident.io, Squadcast, xMatters, BigPanda, Moogsoft, Better Stack, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine but fragmented open-source presence**, shaped heavily by recent archival and acquisition events. **Grafana OnCall OSS** was the most complete open-source on-call platform, but its repository was **archived on March 24, 2026**—existing deployments still run, but Cloud Connection features (SMS, phone, mobile push) ended [citation:16]. **Appwrite maintains a fork** with Discord integration and updated dependencies [citation:21]. **Keep** is an open-source alerting CLI positioned as a Prometheus Alertmanager alternative with GitHub Actions-like syntax [citation:15]. **Siren** provides rule templates and multi-tenant alerting over Cortex metrics [citation:3][citation:27]. **PagerLite** offers dead-simple self-hosted on-call for Laravel apps [citation:19]. The gap versus SaaS is **managed notification infrastructure and enterprise-scale reliability**—PagerDuty's 700+ integrations and battle-tested escalation, Rootly's Slack-native incident channels, and xMatters' two-way alerting are commercial capabilities that open-source tools approximate but do not fully replicate.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global IT alerting, on-call, and incident management market is estimated at **$2.5B–$3.5B** and continues to grow at ~12–15% annually as cloud-native microservices increase operational complexity. The sector is **moderately fragmented**, featuring an entrenched enterprise leader (PagerDuty) alongside fast-growing Slack-native challengers (incident.io, Rootly), specialized AIOps platforms (BigPanda, Moogsoft), and unified observability-alerting tools (Better Stack).

## ☁️ SaaS / Hosted Platforms

| Platform | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) | Overview & Best For |
| :--- | :--- | :--- | :--- | :--- |
| **[PagerDuty](https://www.pagerduty.com/)** | From $21/user/mo | Up to 5 users, 1 schedule, 1 escalation policy, 100 SMS/phone/mo | $1.4B+ market cap / ~$493M rev | **Leader in alerting, escalation & on-call paging** (700+ integrations). Best for large orgs needing battle-tested routing at scale. |
| **[BigPanda](https://www.bigpanda.io/)** | From ~$2,000/mo (annual credit tiers) | Proof-of-value assessment by request (no self-serve free tier) | $1.2B valuation / ~$80M ARR | **AI-driven alert correlation at enterprise scale**. Best for large orgs drowning in alert noise from dozens of monitoring tools. |
| **[incident.io](https://incident.io/)** | From $15/user/mo (+$10/user/mo on-call) | Up to 5 seats, 1 schedule, 1 workflow, 1 status page, 2 integrations | $400M valuation / ~$20M ARR | **Slack-first incident management** with AI SRE and automated postmortems. Best for engineering-led teams living in Slack. |
| **[xMatters](https://www.xmatters.com/)** | From $16/user/mo | Up to 5 users, unlimited email & mobile push (no SMS/voice, 90-day retention) | $240M acq. (Everbridge) / ~$50M+ ARR | **Two-way alerting with workflow automation** (acknowledge/escalate from message). Best for teams wanting actionable alerts. |
| **[Rootly](https://rootly.com/)** | From $20/user/mo | 14-day free trial, full Pro features, no CC required | ~$150M est. valuation / ~$5M–$10M ARR | **Slack, Google Chat & Teams-native incident management** with AI summaries. Best for SRE/platform teams wanting chat-embedded response. |
| **[Better Stack](https://betterstack.com/)** | From $29/mo | Up to 10 monitors, 1 status page, 3 GB logs (3-day retention) | ~$70M–$93M est. valuation / ~$4M ARR | **Uptime monitoring bundled with incident management & on-call**. Best for teams wanting unified monitoring and alerting. |
| **[Moogsoft (Dell)](https://www.moogsoft.com/)** | From ~$417/mo | Guided POC trial by request (no permanent free tier) | ~$50M est. rev (acquired by Dell) | **AIOps noise reduction** grouping alerts into Situation Rooms. Best for large estates with many monitoring sources. |
| **[Opsgenie (Atlassian)](https://www.atlassian.com/software/opsgenie)** | Legacy (EOL Apr 5, 2027) | New sales stopped June 4, 2025; existing accounts only | ~$50M+ est. rev (Atlassian) | **Alerting & on-call with Jira integration**—sunsetting April 2027. Do not adopt for new deployments; plan migration. |
| **[Squadcast](https://www.squadcast.com/)** | From $9/user/mo | 14-day free trial, full Pro features, no CC required | ~$7M–$10M ARR | **Alerting, on-call, runbooks & status pages** at an accessible price. Best for SMBs and mid-sized SRE teams. |

## 🛠️ Open-Source GitHub Projects

- **[Keep](https://github.com/keephq/keep)** [![GitHub stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers)  
  **Open-source alerting CLI alternative to Prometheus Alertmanager or Grafana Alerts—for all observability tools** [citation:15]. **Key advantages**: **simple, intuitive GitHub Actions-like syntax**; **declarative alerting** managed and versioned in source control; **alerts from multiple data sources** for added context; **freedom from vendor lock-in** [citation:15]. **Best for**: teams wanting declarative, vendor-neutral alerting across multiple observability tools—accepting that it is an alerting CLI, not a full incident management platform [citation:15].

- **[Prometheus Alertmanager](https://github.com/prometheus/alertmanager)** [![GitHub stars](https://img.shields.io/github/stars/prometheus/alertmanager?style=social&color=white)](https://github.com/prometheus/alertmanager/stargazers)  
  **The industry-standard open-source alert router** for Prometheus and compatible monitoring systems—handles deduplication, grouping, silencing, inhibition, and routing to email, Slack, PagerDuty, and webhooks. **Best for**: cloud-native and Kubernetes teams needing battle-tested alert routing without a full on-call scheduling UI.

- **[GoAlert](https://github.com/target/goalert)** [![GitHub stars](https://img.shields.io/github/stars/target/goalert?style=social&color=white)](https://github.com/target/goalert/stargazers)  
  **Open-source on-call scheduling, automated escalation, and notification platform** built by Target—supports SMS, voice calls, Slack, and webhooks with rotation management and schedules. **Best for**: organizations wanting a self-hosted, enterprise-tested alternative to PagerDuty for on-call paging.

- **[Appwrite's Grafana OnCall Fork](https://github.com/appwrite/grafana-oncall)** [![GitHub stars](https://img.shields.io/github/stars/appwrite/grafana-oncall?style=social&color=white)](https://github.com/appwrite/grafana-oncall/stargazers)  
  **Fork of archived Grafana OnCall OSS**—maintained by Appwrite for its own use [citation:21]. **What's different**: **Discord integration**, **SMS through MSG91** alongside Twilio, Zvonok, Exotel; runs on **Grafana 13.2, React 19, and Django 5.2 LTS** [citation:21]. **Critical caveats**: **no support and no roadmap**; plugin is **unsigned**; **mobile app does not work** [citation:21]. **Best for**: teams already on Grafana OnCall OSS wanting updated dependencies and Discord integration [citation:21].

- **[PagerLite](https://github.com/pagerlite/laravel)** [![GitHub stars](https://img.shields.io/github/stars/pagerlite/laravel?style=social&color=white)](https://github.com/pagerlite/laravel/stargazers)  
  **Dead-simple, self-hosted on-call and paging system for Laravel**—"in the spirit of Horizon and Telescope" [citation:19]. **Features**: **drag-and-drop day-based on-call calendar**, **escalation chain** with configurable timeout, **acknowledge & resolve** from dashboard, and **email notifications** [citation:19]. **Best for**: Laravel applications wanting embedded on-call scheduling and escalation without a separate SaaS vendor [citation:19].

- **[Siren](https://github.com/goto/siren)** [![GitHub stars](https://img.shields.io/github/stars/goto/siren?style=social&color=white)](https://github.com/goto/siren/stargazers)  
  **Alerting on metrics using Cortex metrics in a DIY configuration**—define templates with Go templates, manage bulk rules via YAML files, with **multi-tenancy** and **receivers** for Slack, PagerDuty, and email [citation:3][citation:27]. **Best for**: teams wanting DIY alerting over Cortex metrics with template reuse and multi-tenancy [citation:3].

- **[reliability-kit](https://pypi.org/project/reliability-kit/)**  
  **Your SRE program in a weekend**—SLOs, on-call, incidents, and AI triage all from **one YAML file** [citation:9]. **MIT licensed, no signup, no SaaS, no dependencies** [citation:9]. **Best for**: teams wanting a structured SRE program with alert auditing and AI-assisted triage—accepting that it is a kit/tooling, not a hosted paging service [citation:9].

### Additional Strong Open-Source Options

- **repoduty** — Open-source incident management and on-call for repos, pipelines, and services—one tile per service, automatic P1/P3 incidents, on-call rotations, escalation, and an Events API with **no per-seat fees** [citation:4]. **Status**: alpha (0.1.0)—incident engine, portal, auth, and Events API tested; Teams/Slack/email notifications implemented but not verified against real channels [citation:4]. **Best for**: teams wanting seat-free self-hosted incident management for CI/CD pipelines—accepting alpha maturity [citation:4].
- **OncallKit** — Open-source on-call scheduling and management platform for SRE and security teams—flexible multi-layer rotations, escalation policies, multi-channel notifications (Slack, Teams, Email, SMS, Phone), alert integrations (Prometheus, Datadog, Grafana, webhooks), real-time dashboard, calendar sync [citation:24]. **Best for**: teams wanting a self-hosted on-call platform with broad integration support—accepting that it is a newer project [citation:24].
- **Onotify** — Drop-in replacement for Prometheus Alertmanager with **serverless architecture**—first-party user authentication, shareable links to alerts, pagination, complete event history, native comments and acknowledgements that **synchronize with downstream alert providers** (acknowledge in PagerDuty and it reflects in Onotify) [citation:5]. **Best for**: teams frustrated with Alertmanager's lack of authentication, history, and acknowledgements—accepting that it is a newer project from Cloudflare/DuckDuckGo engineers [citation:5].

**Frameworks for building custom systems**: For **declarative, vendor-neutral alerting across multiple tools**, **Keep** provides GitHub Actions-like syntax with source-control versioning—accepting that it is an alerting CLI, not a full incident platform [citation:15]. For **DIY alerting over Cortex metrics with template reuse**, **Siren** provides rule templates, multi-tenancy, and alert history [citation:3]. For **embedded on-call in Laravel applications**, **PagerLite** provides drag-and-drop calendars and escalation chains—accepting email-only notifications [citation:19]. For **teams already on Grafana OnCall OSS**, **Appwrite's fork** provides Discord integration and updated dependencies—accepting no vendor support [citation:21]. For **a structured SRE program with alert auditing**, **reliability-kit** provides SLOs, on-call templates, and AI-assisted triage from one YAML file [citation:9]. **No open-source project matches PagerDuty's 700+ integrations and battle-tested escalation reliability** or **Rootly's Slack-native incident channel automation**—those are commercial platform capabilities [citation:1][citation:11].

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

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

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-IT-Alerting-Incident-Notification&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-IT-Alerting-Incident-Notification&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome IT Alerting & Incident Notification**! If this curated list helped you evaluate on-call, alerting, or incident response tools, please **star ⭐, fork 🍴, and share** the repository with your SRE and platform engineering peers.

☕ [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)
