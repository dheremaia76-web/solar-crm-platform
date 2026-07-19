# Solar CRM Platform

A complete CRM built for a solar-installation business: lead capture → sales pipeline →
project delivery → invoicing, with multi-channel communication and AI-driven follow-up
automation. Spans a web app, a REST API, and a dedicated integration service.

> Built as client work. This README describes the engineering only — no client data,
> names, domains, or credentials are included.

---

## Architecture at a glance

```
  Facebook Leads · Gmail · Google Calendar · 3CX · Voice
        │  (webhooks / polling)
        ▼
  ┌──────────────────────────┐        ┌──────────────────────┐
  │ integrator (NestJS)      │        │ analytics (FastAPI)  │
  │ email·sms·messenger·voice│        │ NLQ · ML predictions │
  │ follow-up agents · cron  │        └──────────┬───────────┘
  └───────────┬──────────────┘                   │
              │ HTTP / DB events                  │ reads
              ▼                                   ▼
  ┌──────────────────────────┐        ┌──────────────────────┐
  │ twenty-api (NestJS)      │◄──────►│ PostgreSQL (~35 ent.)│
  │ 35+ modules · RBAC       │  TypeORM│ LISTEN/NOTIFY triggers│
  └───────────┬──────────────┘        └──────────────────────┘
              │ REST                         ▲
              ▼                              │ BullMQ (Redis)
  ┌──────────────────────────┐        ┌──────────────────────┐
  │ twenty-web (Next.js 15)  │        │ sms-send · email-send│
  │ React 19 · Mapbox        │        └──────────────────────┘
  └──────────────────────────┘
```

## Components

| App | Role | Stack |
|-----|------|-------|
| **twenty-api** | CRM core — business logic, auth, audit | NestJS 11, TypeORM, JWT + bcrypt, role-based permissions |
| **twenty-web** | Operator UI | Next.js 15 (App Router), React 19, TanStack Query, Radix UI, Mapbox GL |
| **integrator** | Multi-channel integration + automation hub | NestJS, BullMQ, `@nestjs/schedule` |
| **analytics** | Ask-your-data insights | Python / FastAPI + ML models |

## Backend modules (twenty-api)

35+ domain modules, grouped:

- **Leads** — public-leads, lead-source-tracking, pending-leads
- **Solar** — solar-projects, solar-proposals, equipment, rebate-scraper
- **CRM core** — people, jobs, contact-notes, contact-merge
- **Transactions** — invoices, payments, proposals, documents
- **Automation** — messenger-bot, notifications, workflow-instance, automation-rule
- **Ops** — analytics, bot-monitoring, support-tickets, compliance-dashboard

## Integration & automation (integrator)

The integration service is where the system earns its keep — turning inbound signals
into pipeline actions:

| Channel | Handling |
|---------|----------|
| Email | IMAP/SMTP sync, template render, BullMQ `email-send` |
| SMS | Outbound delivery via BullMQ `sms-send` |
| Facebook | Lead-ad ingestion + daily ad-insights cron |
| Messenger | Webhook-driven, signature-verified conversations |
| Calendar / Phone / Voice | Google Calendar, 3CX, voice agent |
| Follow-up agents | LLM-driven re-engagement, post-install, support chat |

**Scheduled + event-driven:**
- `@Cron` jobs — ad insights (daily), follow-up agent (every 2h), post-install (daily),
  stage progression (hourly).
- **Postgres LISTEN/NOTIFY** — standalone listeners react to person/proposal changes
  (e.g. a proposal acceptance kicks off the post-acceptance workflow) instead of polling.
- **Automation rules** — an entity-agnostic trigger → action framework stored in the DB.

## Data model highlights

~35 entities. Core ones:

- `person` — contact/lead record (status, tags, timestamps)
- `solar_project` — installation (system size, panel brand, status, completion date)
- `invoice` / `payment` — billing
- `job` — service requests
- `workflow_instance` / `workflow_step` — automation execution tracking
- `automation_rule` — trigger/action templates
- `activity_log` — audit + agent-action trail
- `equipment_item` / `project_equipment` — equipment catalog & links

## Analytics service

A separate Python / FastAPI service provides natural-language queries over the CRM data
plus ML models for lead scoring, conversion-probability prediction, best-contact-time
modelling, and scheduled reporting.

## Folder structure

```
apps/
  twenty-api/   src/modules/*         (CRM domains)
  twenty-web/   src/app/{(auth),(dashboard),(public)}
  integrator/   src/{email,sms,messenger,facebook,google,agents,compliance,…}
database-migrations/   n8n-workflows/   email-templates/   chatbot-widget/
```

---

*Client project — showcasing the architecture and engineering, not the client.*
