# CRM Alternatives & Custom Approach

> Comparison for Stancomplect digitalization project.
> Evaluated against: B2B company-centric model, machine/asset tracking, service tickets, messenger intake, self-hosted, extensible.

---

## 1. Odoo Community

**https://github.com/odoo/odoo**

Open-source ERP/CRM platform. Python + PostgreSQL. The baseline option from the original proposal.

**Built-in:**
- CRM (pipeline, companies, contacts)
- Helpdesk (tickets, SLA, channels)
- Maintenance (asset tracking, planned ТО, failure tracking)
- Inventory / spare parts
- Invoicing
- Employee management
- Email integration

**What's missing / needs custom work:**
- Messenger intake (WhatsApp/Telegram/Viber) — custom module required
- Machine-centric ticket model — Odoo is more generic, needs adapting
- Mobile PWA for field engineers — needs custom build

**Issues:**
- Module system is powerful but has a steep learning curve
- Community vs Enterprise gap: some useful modules are Enterprise-only
- UI is dated and heavy; customizing it is painful
- Performance can degrade with many modules enabled
- Licensing: LGPL for Community, but addons ecosystem is mixed — some community modules have restrictive licenses

---

## 2. ERPNext / Frappe Framework

**https://erpnext.com — https://frappeframework.com — https://github.com/frappe/erpnext**

ERPNext is the full ERP product. Frappe is the underlying Python meta-framework — you can use Frappe alone without ERPNext and build your own modules on top.

**Built-in (Frappe Framework):**
- Doctype system — define entities (like Machine, Ticket) as JSON config, get forms + list views + REST API automatically
- Role-based access control
- File attachments
- Email integration
- Background jobs
- REST API for every Doctype out of the box
- Web portal (basic)
- Multi-tenancy

**Built-in (ERPNext on top):**
- CRM, helpdesk, maintenance, inventory, accounting, HR — full ERP

**What's missing / needs custom work:**
- Messenger intake — no native integration
- Mobile PWA — possible but non-trivial in Frappe's template system
- Machine-centric service model — needs custom Doctypes (straightforward in Frappe)

**Issues:**
- Frappe is opinionated and has a learning curve
- ERPNext is heavy if you only need 20% of it; using Frappe alone means building more yourself
- Python 3 + MariaDB (not Postgres) — MariaDB is the default, Postgres support exists but is secondary
- UI is functional but not modern
- Documentation quality is inconsistent

**Best for:** If you want to build a custom app with a proper framework and don't mind Python + MariaDB. Frappe's Doctype system genuinely accelerates building custom entities.

---

## 3. EspoCRM

**https://www.espocrm.com — https://github.com/espocrm/espocrm**

Lightweight open-source CRM. PHP + MySQL/PostgreSQL. Designed to be extended without being an ERP.

**Built-in:**
- Companies (Accounts), Contacts, Leads pipeline
- Cases (basic helpdesk tickets)
- Activities (calls, meetings, tasks)
- Email integration (IMAP/SMTP)
- REST API for all entities
- Entity Manager — add custom entities, fields, relationships through the UI without code
- Role-based access control
- Webhooks
- Basic reporting

**What's missing / needs custom work:**
- Machine/asset tracking — custom entity (easy to add via Entity Manager)
- Messenger intake — custom integration via webhooks/API
- Service scheduling / planned ТО — custom
- Invoicing — not included, needs custom module or external
- Mobile PWA — not included

**Issues:**
- PHP — may not align with your stack preference
- Extension model has a ceiling: simple customizations are easy, deep changes require understanding Frappe-style PHP OOP
- Community is smaller than Odoo/ERPNext
- Cases module is too simple for a machine-centric service workflow

**Best for:** Quick start with a real CRM core (companies, contacts, pipeline) that you extend via API and custom entities. Good if you want a managed admin UI without building everything from scratch.

---

## 4. Twenty

**https://twenty.com — https://github.com/twentyhq/twenty**

Modern open-source CRM. TypeScript + React + GraphQL + PostgreSQL. Designed as an open-source alternative to Salesforce/HubSpot.

**Built-in:**
- Companies, People, custom objects
- Kanban pipeline views
- Timeline / activity history
- GraphQL + REST API (auto-generated from schema)
- Webhook support
- Email sync (Gmail/Outlook)
- Metadata API — define new objects/fields via API

**What's missing / needs custom work:**
- Helpdesk / tickets — not built in
- Machine/asset tracking — custom object (supported via metadata API)
- Service scheduling / ТО — not built in
- Invoicing — not built in
- Messenger intake — custom
- Mobile PWA — not built in

**Issues:**
- Still in early stages (v0.x as of 2024) — API and data model change between releases
- React frontend — harder to fork/customize if you dislike React
- Thinner ecosystem — fewer community extensions
- Missing most service-management functionality; would need significant custom build on top

**Best for:** If you want a modern, API-first CRM core and are comfortable building most of the service layer yourself. Good GraphQL API is a plus if your BFF speaks GraphQL.

---

## 5. Custom Stack (Build Your Own)

No CRM product — full ownership of schema, logic, and UI.

**Recommended foundation:**

| Layer | Option A | Option B |
|-------|----------|----------|
| Database + Auth + Realtime | Supabase (self-hosted) | Plain PostgreSQL + custom auth |
| API / BFF | FastAPI (Python) | Hono / Express (Node/TS) |
| Admin UI | Refine + shadcn/ui | Vue + PrimeVue / Svelte + custom |
| Mobile PWA | SvelteKit PWA | Vue 3 PWA |
| Background jobs | Celery (Python) | BullMQ (Node) |
| Messenger intake | Custom webhook handlers | Chatwoot (self-hosted) as front layer |

**Supabase self-hosted:** https://github.com/supabase/supabase
Postgres + PostgREST (auto REST API) + Auth + Realtime + Storage. You own the schema entirely.

**Chatwoot (optional messaging layer):** https://github.com/chatwoot/chatwoot
Open-source, handles WhatsApp/Telegram/Viber/email in one inbox. Has webhook API to push conversations into your system. Avoids building the messenger normalization layer from scratch.

**What you build:**
- Full data model (companies, regions, machines, tickets, jobs, invoices, servicemen)
- Business logic (ticket assignment, ТО scheduling, invoice generation)
- Manager dashboard
- Engineer mobile PWA
- AI integration (classification, transcription, RAG)
- Messenger intake (or delegate to Chatwoot)

**Issues:**
- Everything is your responsibility: auth edge cases, migrations, performance tuning
- Longer time to first working product vs extending an existing CRM
- No pre-built reporting — analytics dashboard needs to be built
- Risk of under-engineering early data model decisions that are expensive to change later

**Best for:** When the workflow is specific enough that existing CRMs create more friction than they save. Strong selling point to clients ("built for your exact process"). Full control over AI integration. No licensing concerns.

---

## Summary

| | Odoo Community | ERPNext / Frappe | EspoCRM | Twenty | Custom |
|---|---|---|---|---|---|
| Stack | Python / PG | Python / MariaDB | PHP / MySQL | TS / PG | Your choice |
| Setup complexity | High | High | Medium | Medium | High (initial) |
| Built-in service/maintenance | ✓ | ✓ | Partial | ✗ | Build |
| Machine/asset tracking | ✓ | ✓ (custom Doctype) | Custom entity | Custom object | Build |
| Invoicing | ✓ | ✓ | ✗ | ✗ | Build |
| REST API | ✓ | ✓ | ✓ | ✓ (GraphQL+REST) | Build |
| Messenger intake | Custom | Custom | Custom | Custom | Build |
| Extension ceiling | Medium | High | Medium | Medium | None |
| Ownership of codebase | Partial | Partial | Partial | Partial | Full |
| Pitching as bespoke | Weak | Weak | Weak | Weak | Strong |

---

*Last updated: 2026-06-02*
