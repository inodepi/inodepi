<p align="center">
  <img src="assets/readme-banner.png" alt="inodepi — n8n automation architect. Your operations, wired end to end." width="100%" />
</p>

**AI receptionist + follow-up systems for local service businesses.** I build the AI receptionist and the n8n workflows behind it — answering missed calls, chasing quotes, booking appointments, invoicing — so revenue stops leaking. One build, one handover. You own everything.

Nine years in high-volume BPO operations taught me where manual work hides. If it's repetitive, I'll automate it.

<p align="left">
  <img src="https://img.shields.io/badge/4_automations-running_in_production-f5a623?style=for-the-badge" alt="4 automations running in production" />
  <img src="https://img.shields.io/badge/default_stack-n8n-f5a623?style=for-the-badge&logo=n8n&logoColor=white" alt="Default stack: n8n" />
  <img src="https://img.shields.io/badge/experience-9_yrs_high--volume_ops-1b3a5c?style=for-the-badge" alt="9 years in high-volume operations" />
  <img src="https://img.shields.io/badge/status-available_for_build_work-2ea44f?style=for-the-badge" alt="Available for new build work" />
</p>

🌐 Portfolio, case studies and live demos: **[inodepi.dev](https://inodepi.dev)**

## 🎙 AI receptionist

| Build | What it does | Open |
|---|---|---|
| **Ridgeworks AI Receptionist** | Live browser demo: Retell answers as a fictional roofing company's receptionist, qualifies the caller and emails a summary + ballpark quote seconds after hangup. | [talk to it](https://inodepi.dev/demo/ridgeworks/#call) · [how it works](https://inodepi.dev/voice-receptionist/) · [repo](https://github.com/inodepi/ridgeworks-ai-receptionist) |
| **Voice Receptionist** | The Retell + n8n build behind the demo: one question per turn, letter-by-letter email readback, summary and quote on `call_analyzed`. | [case study](https://inodepi.dev/voice-receptionist/) · [repo](https://github.com/inodepi/voice-receptionist) |

## 🔁 Lead follow-up & ops

The call nobody answered, the lead nobody researched, the lead that went quiet, the invoice nobody chased.

| Build | What it does | Open |
|---|---|---|
| **Lead Intake** | One submit writes the row, posts a team alert and emails the lead a confirmation, with contact windows in their own timezone. | [case study](https://inodepi.dev/lead-intake/) · [repo](https://github.com/inodepi/lead-intake) |
| **AI Lead Enrichment** | Three n8n workflows enrich each lead from its own site, send 25 researched emails a day at 09:30 local, and follow up four times until someone replies. | [case study](https://inodepi.dev/lead-enrichment/) · [repo](https://github.com/inodepi/lead-enrichment) |
| **Dead Lead Retrieval** | A daily n8n run sends context-aware check-ins to dormant leads, flips the row to `Sent` and pings Discord with “{name} is haunting you”. A reply marks the row `Replied`. | [case study](https://inodepi.dev/dead-lead-retrieval/) · [repo](https://github.com/inodepi/dead-lead-retrieval) |
| **AR Invoice Reminder** | A daily n8n run computes days overdue, sends a tone-matched reminder signed from your inbox, writes the follow-up back to the row and pings Discord with the client, invoice and amount. | [case study](https://inodepi.dev/ar-invoice-reminder/) · [repo](https://github.com/inodepi/ar-invoice-reminder-agent) |

## 🌐 Websites

| Build | What it does | Open |
|---|---|---|
| **Websites that catch the lead** | Five concept builds for local service businesses — roofing, heating and cooling, towing, cabin rental and dental — each with the intake, booking or follow-up wired behind it. | [websites](https://inodepi.dev/websites/) · [repo](https://github.com/inodepi/inodepi.github.io) |

## 🛠 What I build

- **Multi-workflow systems** — chained workflows, sub-workflows and shared state, built to survive production traffic.
- **API & webhook integrations** — REST and GraphQL, inbound webhooks, auth, pagination, retries and rate limits.
- **AI pipelines** — classification, extraction, retrieval and agent steps grounded in your own data, with fallbacks.
- **Data sync & enrichment** — CRM, sheets and databases kept aligned while records move.
- **Observability & error handling** — structured logs, alerts, idempotent retries and dead-letter paths.

Typical stack: `n8n` · `REST & GraphQL` · `Webhooks` · `AI models` · `Postgres`

## 🤖 Featured builds

| Build | What it does | Open |
|---|---|---|
| **Lead Intake** | One submit writes the row, posts a team alert and emails the lead a confirmation, with contact windows in their own timezone. | [case study](https://inodepi.dev/lead-intake/) · [repo](https://github.com/inodepi/lead-intake) |
| **AI Lead Enrichment** | Three n8n workflows enrich each lead from its own site, send 25 researched emails a day at 09:30 local, and follow up four times until someone replies. | [case study](https://inodepi.dev/lead-enrichment/) · [repo](https://github.com/inodepi/lead-enrichment) |
| **Dead Lead Retrieval** | A daily n8n run sends context-aware check-ins to dormant leads, flips the row to `Sent` and pings Discord with “{name} is haunting you”. A reply marks the row `Replied`. | [case study](https://inodepi.dev/dead-lead-retrieval/) · [repo](https://github.com/inodepi/dead-lead-retrieval) |
| **AR Invoice Reminder** | A daily n8n run computes days overdue, sends a tone-matched reminder signed from your inbox, writes the follow-up back to the row and pings Discord with the client, invoice and amount. | [case study](https://inodepi.dev/ar-invoice-reminder/) · [repo](https://github.com/inodepi/ar-invoice-reminder-agent) |
| **Websites** | Five concept builds for local service businesses — roofing, heating and cooling, towing, cabin rental and dental — with the intake, booking or follow-up wired behind each. | [websites](https://inodepi.dev/websites/) |

## 🚀 How it works

1. **Systems audit** — we map where work enters, where it stalls, and which tool owns the truth. You leave with a written system diagram and a scoped build plan, whether or not we build together.
2. **Design the graph** — triggers, data contracts, sub-workflows, fallbacks, and the order things fail in. Nothing is built until the plan is approved.
3. **Build & hand over** — built and tested against real payloads, documented, and deployed with monitoring. You keep ownership of every account and credential.

Scope and timeline are agreed before the build starts. If n8n is not the right fit for your stack, or automation is not worth it, the audit will say so.

## 📬 Contact

* **📅 Discovery call:** [Book a 15-minute call](https://zcal.info/ApicTNfU3q7JZiNPLAa8)
* **📧 Email:** [christian@inodepi.dev](mailto:christian@inodepi.dev)
* **⏱ Response:** Replies within one business day

No pitch deck. Bring the process that hurts and the tools it touches.

<p align="left">
  <a href="https://zcal.info/ApicTNfU3q7JZiNPLAa8">
    <img src="https://img.shields.io/badge/Book_a_call-15_min-f5a623?style=for-the-badge&logo=zoho&logoColor=white" alt="Book a 15-minute call" />
  </a>
  <a href="mailto:christian@inodepi.dev">
    <img src="https://img.shields.io/badge/Email-Say_Hi-eaf0f8?style=for-the-badge" alt="Email" />
  </a>
</p>

> **Irrational. Just like π.**
> Portfolio, case studies and live demos: [inodepi.dev](https://inodepi.dev)
