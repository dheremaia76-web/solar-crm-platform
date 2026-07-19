# Solar CRM Platform

A complete, single-tenant CRM built for a solar-installation business:
lead capture → sales pipeline → invoicing, across a web app, a mobile PWA, and a
background integration service. Includes an AI analytics layer for insights and predictions.

> Built as client work. This README describes the engineering only — no client data,
> names, or credentials are included.

---

## What it does

- **Lead capture → pipeline → invoicing** — the full customer journey in one system
- **Multi-surface** — web app, mobile PWA, and a background integration service
- **Integrations** — email (IMAP/SMTP), calendar, and lead-ad sync
- **AI analytics** — natural-language queries over the CRM data, ML lead scoring,
  conversion-probability predictions, best-contact-time modelling, scheduled reports

## How it's built

| Component | Tech |
|-----------|------|
| API | NestJS (JWT auth, role-based access) |
| Web app | Next.js 15 |
| Analytics service | Python / FastAPI + ML models |
| Mobile | Progressive Web App |
| Database | PostgreSQL (large multi-table schema) |
| Automation | Scheduled sync jobs, event listeners, circuit-breaker failover |

## Engineering notes

- **Event-driven automation** — database change-listeners trigger downstream
  workflows (notifications, sequences) rather than polling everything.
- **Resilient integrations** — external syncs (email, calendar, ad platforms) use
  circuit breakers with exponential backoff so one failing account can't stall the rest.
- **Ask-your-data analytics** — a natural-language layer turns plain questions into
  insights, backed by ML models for scoring and prediction.

---

*Client project — showcasing the architecture and engineering, not the client.*
