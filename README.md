# Solar CRM Platform

A complete CRM built for a solar-installation business: lead capture → sales pipeline →
project delivery → invoicing, with multi-channel communication and AI-driven follow-up
automation. Spans a web app, a REST API, and a dedicated integration service.

Its defining strength is **automation depth** — turning inbound signals (ads, forms,
email, calls) into pipeline actions with almost no manual touch.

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
  └───────────┬──────────────┘                   │ reads
              │ HTTP / DB events                  │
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

Four cooperating pieces, each with one clear job: an **API** for business logic and audit,
a **web** app for operators, an **integrator** that owns every external channel, and a
Python **analytics** service for insights.

---

## Components

| App | Role | Stack |
|-----|------|-------|
| **twenty-api** | CRM core — business logic, auth, audit | NestJS 11, TypeORM, JWT + bcrypt, role-based permissions |
| **twenty-web** | Operator UI | Next.js 15 (App Router), React 19, TanStack Query, Radix UI, Mapbox GL |
| **integrator** | Multi-channel integration + automation hub | NestJS, BullMQ, `@nestjs/schedule` |
| **analytics** | Ask-your-data insights | Python / FastAPI + ML models |

---

## Module map

### twenty-api — CRM domains (35+ modules)

```
┌──────────────────────────────────────────────────────────┐
│ CORE CRM        people · jobs · contact-notes · contact-  │
│                 merge · tags                              │
├──────────────────────────────────────────────────────────┤
│ SOLAR DOMAIN    solar-projects · solar-proposals ·        │
│                 equipment · rebate-scraper                │
├──────────────────────────────────────────────────────────┤
│ LEADS           public-leads · lead-source-tracking ·     │
│                 pending-leads                             │
├──────────────────────────────────────────────────────────┤
│ TRANSACTIONS    invoices · payments · proposals ·         │
│                 documents                                │
├──────────────────────────────────────────────────────────┤
│ AUTOMATION      messenger-bot · notifications ·           │
│                 workflow-instance · automation-rule       │
├──────────────────────────────────────────────────────────┤
│ OPS / MONITOR   analytics · bot-monitoring ·              │
│                 support-tickets · compliance-dashboard    │
└──────────────────────────────────────────────────────────┘
```

**Auth:** JWT (access + refresh) with bcrypt password hashing and role-based permissions
(`ROLE_PERMISSIONS` mapping roles → allowed operations, enforced by a guard).

### integrator — the channel & automation hub

This is where the system earns its keep. Every external system connects here, and every
automated action originates here:

| Module | Handles |
|--------|---------|
| `email` | IMAP/SMTP sync, template render, BullMQ `email-send` |
| `sms` | Outbound delivery via BullMQ `sms-send` |
| `facebook` | Lead-ad ingestion + daily ad-insights cron |
| `messenger` | Webhook-driven, signature-verified conversations |
| `google` | Calendar + Gmail integration |
| `3cx` / `vapi` | Phone system + voice-call agent |
| `geolocation` | Reverse geocoding |
| `agents` | LLM-driven follow-up, post-install, support chat, pipeline health |
| `compliance-*` | Document intake, reminders, upload flows |

---

## Automation & data flow

The heart of the platform: inbound signals become pipeline actions automatically, through
**three complementary mechanisms**.

```
1. SCHEDULED (@Cron)          2. EVENT-DRIVEN (LISTEN/NOTIFY)   3. RULES (DB-defined)
   ad insights   (daily)         person changed  ──┐              trigger → action
   follow-up     (every 2h)      proposal accepted ─┼─► workflow    templates stored
   post-install  (daily)                            │   kicked off  in the database,
   stage advance (hourly)        standalone listener┘               entity-agnostic
        │                              │                                 │
        └──────────────┬───────────────┴─────────────────┬──────────────┘
                       ▼                                  ▼
                 BullMQ queues (Redis)            twenty-api business logic
                 sms-send · email-send            + activity_log audit trail
```

- **Scheduled** — `@Cron` jobs re-engage leads, chase post-install steps, and progress
  follow-up stages on a clock.
- **Event-driven** — standalone Postgres **LISTEN/NOTIFY** listeners react to person and
  proposal state changes (e.g. a proposal acceptance triggers the post-acceptance workflow)
  instead of polling everything.
- **Rules** — an entity-agnostic **trigger → action** framework stored in the DB, so new
  automations don't need new code.

All outbound work (SMS, email) flows through **Redis-backed BullMQ queues**, so delivery is
retried and decoupled from the request that triggered it.

---

## Data model highlights

~35 entities. The core ones and how they relate:

```
        person ──1:n── solar_project ──1:n── project_equipment ──n:1── equipment_item
          │                  │
          ├─1:n─ contact_note ├─1:n─ invoice ──1:n── payment
          ├─1:n─ job          └─1:n─ proposal
          └─1:n─ activity_log  (audit + agent-action trail)

  automation_rule ──► workflow_instance ──1:n── workflow_step
```

- `person` — contact/lead record (status, tags, timestamps)
- `solar_project` — installation (system size, panel brand, status, completion date)
- `invoice` / `payment` — billing
- `job` — service requests
- `workflow_instance` / `workflow_step` — automation execution tracking
- `automation_rule` — trigger/action templates
- `activity_log` — audit + agent-action trail
- `equipment_item` / `project_equipment` — equipment catalog & project links

---

## Analytics service

A separate Python / FastAPI service provides **natural-language queries** over the CRM data
plus ML models for **lead scoring**, **conversion-probability prediction**,
**best-contact-time** modelling, and **scheduled reporting** — insight without the operator
writing a single query.

---

## Frontend (twenty-web)

Next.js 15 App Router, grouped by access:

- `(auth)` — login
- `(dashboard)` — the operator workspace: contacts, pipeline, calendar, email, sms,
  projects, solar-proposals, solar-configurator, equipment, compliance, analytics, reports,
  maps, messenger-bot, settings
- `(public)` — public lead-capture forms, booking, compliance upload

Built with React 19, TanStack Query for server state, Radix UI, Framer Motion, and Mapbox
GL for the map views.

---

## Folder structure

```
apps/
  twenty-api/   src/modules/*         (CRM domains)
  twenty-web/   src/app/{(auth),(dashboard),(public)}
  integrator/   src/{email,sms,messenger,facebook,google,agents,compliance,…}
database-migrations/   n8n-workflows/   email-templates/   chatbot-widget/
```

---

## Tech summary

| Layer | Stack |
|-------|-------|
| Backend | NestJS 11, TypeORM, PostgreSQL, Redis, BullMQ, `@nestjs/schedule` |
| Frontend | Next.js 15, React 19, TanStack Query, Radix UI, Mapbox GL |
| Auth | JWT, bcrypt, role-based permissions |
| AI / ML | LLM follow-up agents; FastAPI analytics with ML models |
| Integrations | SMTP/IMAP, Facebook Graph, Google APIs, SMS, 3CX, voice |
| Automation | `@nestjs/schedule` crons, Postgres LISTEN/NOTIFY, DB-defined rules, n8n |

---

*Client project — showcasing the architecture and engineering, not the client.*
