<div align="center">

<img src="bp2-hero.svg" alt="Ethan Pereira, full-stack developer. An engineering-drawing style sheet: business software end to end, AI where it earns its place. A system diagram shows UI, API, data and infrastructure, with an AI component attached to the API. The title block reads: drawn by Ethan Pereira, discipline full-stack and AI." width="100%">

<br>

**[Portfolio](https://ethanpereira3.github.io/personal-site/)** &nbsp;·&nbsp; Full-stack &nbsp;·&nbsp; AI and automation &nbsp;·&nbsp; Building at Advanced Fluro

<br>

[About](#about) &nbsp;·&nbsp; [Problems I solve](#problems-i-solve) &nbsp;·&nbsp; [Skills](#skills-in-depth) &nbsp;·&nbsp; [AI work](#ai-work) &nbsp;·&nbsp; [Case files](#case-files) &nbsp;·&nbsp; [Stack](#stack) &nbsp;·&nbsp; [How I work](#how-i-work)

</div>

<img src="bp2-divider.svg" alt="" width="100%">

## About

I'm a full-stack developer at Advanced Fluro. I build the software a business runs on: an ERP rebuilt from a legacy system, a production-floor tool, a customer-facing website, messaging and lead automation, and the infrastructure underneath. I handle the whole stack, from the interface to the server it runs on, and I stay on to operate what I ship.

A growing part of that work is AI. I add assistants, content pipelines and triage to real products, and I use coding agents to build faster. I read and test what they write before it ships.

I have also built a multi-tenant platform used by 500+ online communities, so I have worked on both internal business tools and products with real user load.

<img src="bp2-map.svg" alt="Systems map. Four connected areas: websites (multilingual sites, payments, configurator); leads and chat (marketplace enquiries, WhatsApp, email); ERP and data (ERPNext, migrations, syncs, reports); shop floor (process capture, tracking, reporting). An AI layer (assistant, content, triage) attaches to websites and leads. Infrastructure, identity, backups and monitoring sit underneath everything." width="100%">

<img src="bp2-divider.svg" alt="" width="100%">

## Problems I solve

| Problem | How I solve it | Where it shows up |
| --- | --- | --- |
| **Manual, repeated data entry** | Integrations and sync jobs that move data between systems once, reconcile it, and stop people retyping. | ERP sync, shop-floor system, lead capture |
| **Slow responses to customers** | An AI assistant that answers first and hands over cleanly, plus auto-replies with sensible waiting rules. | Messaging platform, lead capture |
| **Data trapped in a vendor** | Re-runnable migrations with reconciled totals, and self-hosted replacements the company owns. | ERP migrations, messaging, mail, files |
| **Being found by buyers** | Prerendered pages, structured data, local-language versions, fast pages and a daily content pipeline. | Manufacturer site, content pipeline |
| **Hand-made engineering output** | Rules-driven tools that generate drawings and CAD files from the design tables. | Product configurator |
| **Fragile hosting** | Containers, automated TLS, tested backups with off-site copies, monitoring and a secrets vault. | Self-hosted platform |
| **Scaling a community tool** | Multi-tenant services, a web dashboard and CI around every part. | Community-management platform |
| **Privacy of company data** | Self-hosted models and tools where the content must not leave the company. | Inbox management, identity and files |

<img src="bp2-divider.svg" alt="" width="100%">

## Skills in depth

What I use each tool for, not just that I have touched it.

### Backend and APIs

| Skill | What I use it for |
| --- | --- |
| **Python** | FastAPI and Django services, Discord bots, data pipelines, automation scripts. |
| **Go** | Fiber REST API backing a multi-tenant bot platform. |
| **Node.js** | CMS and APIs, webhook services, a published npm client, dependency-free workers. |
| **PostgreSQL / SQLite / MongoDB / MariaDB** | Schema design, migrations, reconciled data loads, backups. |

### Frontend and apps

| Skill | What I use it for |
| --- | --- |
| **React and Vite** | Shop-floor tool and manufacturer site. |
| **SvelteKit** | Web dashboard for a bot platform. |
| **Next.js** | Regional market site and a multi-tenant ERP. |
| **Tauri** | Desktop companion app. |
| **Accessibility** | I design to WCAG AA targets: semantic HTML, keyboard operation, contrast and reduced-motion support. |

### ERP and business systems

| Skill | What I use it for |
| --- | --- |
| **ERPNext / Frappe** | Deployments, India GST compliance, custom apps. |
| **Migration engineering** | Idempotent import scripts, reconciliation, hourly sync jobs. |
| **Django ERP rewrite** | Behaviour-for-behaviour port with a per-module check list. |

### AI and automation

| Skill | What I use it for |
| --- | --- |
| **LLM APIs (Claude)** | Customer assistant, content drafting, email writing helper. |
| **Prompt and tool design** | Grounding on approved fact sheets, retrieval of business data, guard rails. |
| **Self-hosted models** | Private inbox triage where data must stay in-house. |
| **Coding agents** | I build and maintain systems with agents, with tests and review as the guard rails. |
| **Workflow automation** | Webhooks, queues, cron jobs, lead routing. |

### Infrastructure and security

| Skill | What I use it for |
| --- | --- |
| **Docker, Swarm, Traefik** | Deployments, automatic TLS, reverse proxying. |
| **Cloudflare** | DNS, proxying, object storage, access control. |
| **Identity** | OIDC single sign-on, passwordless codes, passkeys. |
| **Operations** | Backups with integrity checks, retention and off-site copies, monitoring, firewalling, secrets handling. |

### Practice

| Skill | What I use it for |
| --- | --- |
| **Branch, PR and review** | Small changes, review bots on every PR, CI before merge. |
| **Testing** | End-to-end checks on auth flows and data migrations. |
| **Read-only by default** | Integrations that only read from systems of record unless writing is the point. |

<img src="bp2-divider.svg" alt="" width="100%">

## AI work

<img src="bp2-ai.svg" alt="How AI fits into the systems I build: a request goes to a language model, which uses tools and business data, a human reviews the output, and the result is delivered. Feedback from results returns to the start." width="100%">

**What I have built with AI**

- **Customer assistant.** A Claude-based assistant inside a shared inbox. It answers customer chats first, using the company's own knowledge, and hands over to a person cleanly.
- **Content pipeline.** A daily job that researches a keyword, reads the top results, drafts from an approved fact sheet, runs automated quality checks and publishes. It skips topics the site already covers.
- **Writing helper for email campaigns.** An AI writer built into the campaign tool.
- **Private inbox triage.** An AI assistant for a shared mailbox that talks to a model running on company hardware, because the mail must not leave the company.
- **Agent-assisted development.** I build and maintain production systems with coding agents, with tests, review and small changes as the guard rails.

**How I keep it reliable**

- Ground the model on approved facts and real business data, not on whatever it remembers.
- Give it narrow tools and clear hand-over rules to a person.
- Add automated checks before anything is published or sent.
- Keep private data on private models.

<img src="bp2-divider.svg" alt="" width="100%">

## Case files

Each entry covers what it is for, the problem behind it, what I built and what it runs on.

<img src="bp2-work.svg" alt="Drawing index of work categories: platforms and bots, business systems, web and commerce, AI and automation, infrastructure and security, products." width="100%">

### Platforms and bots

#### Community-management platform

- **Use case:** Run and moderate large online communities: staff tooling, logging, support and per-community configuration. Used by 500+ communities.
- **Problem:** Communities need consistent moderation and staff tooling, and a one-off bot per server does not scale to hundreds.
- **What I built:** A multi-tenant system made of a chat bot, a REST API, a web dashboard for per-community settings and a desktop companion app, with CI pipelines for the builds.
- **Stack:** Python (discord.py), Go (Fiber), SvelteKit, MongoDB, Tauri, GitHub Actions

#### Roster, support and moderation bots

- **Use case:** Keep rosters, ranks and training progress in sync for gaming organisations, and port moderation features between community tools.
- **Problem:** Rosters and ranks change constantly and are tedious to keep accurate by hand.
- **What I built:** Bots that read and update a roster board through its API and handle support tickets, moderation and cross-division operations. I use a published API client for the board instead of hand-rolled HTTP.
- **Stack:** Node.js (ESM), discord.js v14, Python, Docker

#### Developer tooling

- **Use case:** Let other developers talk to a third-party board service from Node without learning its API quirks.
- **Problem:** The service has tier checks, revision conflicts and burst limits that are easy to trip over.
- **What I built:** A published npm package (pure ESM) that wraps the API, plus integrations with clan-management services.
- **Stack:** JavaScript (pure ESM), npm, REST APIs

### Business systems

#### Legacy ERP modernisation

- **Use case:** Replace an ageing vendor-hosted ERP with a web application the company controls, so it can be extended and hosted on its own terms.
- **Problem:** The old system was tied to its vendor and hard to extend, yet staff relied on its exact behaviour.
- **What I built:** A Django and PostgreSQL port that matches the old system's behaviour module by module, quirks included. Each module passes a fixed check list before the next starts. Sign-in goes through the company identity provider.
- **Stack:** Python, Django 5, PostgreSQL, Docker, OIDC single sign-on

#### Shop-floor operations system

- **Use case:** Capture production steps on the factory floor and report on them, replacing manual record keeping.
- **Problem:** Typing material and recipe data by hand invites mistakes and gaps in the record.
- **What I built:** A FastAPI and React application that pulls material and recipe data from the ERP, records each process step as it happens and supports reporting. Sign-in via company SSO, with passkeys and passwords as other options.
- **Stack:** Python (FastAPI), PostgreSQL, React, Vite, OIDC, WebAuthn

#### ERP deployments and migrations

- **Use case:** Stand up open-source ERP for separate companies and move their history across without losing a single total.
- **Problem:** Purchasing and stock data was locked in a hosted SaaS ERP, and India GST rules had to be handled correctly from day one.
- **What I built:** ERPNext with India compliance, run as separate stacks per company. Re-runnable import scripts keyed on the source IDs (so a second run skips finished rows), with totals and stock reconciled exactly. An hourly sync job and a small custom app feed data in from the older system.
- **Stack:** ERPNext (Frappe), Python, MariaDB, Docker, cron

#### Multi-tenant ERP

- **Use case:** An ERP product for small and medium Indian businesses, where many companies share one system.
- **Problem:** Small businesses need an ERP that fits their size, and a shared system must keep each tenant's data strictly separate.
- **What I built:** A multi-tenant application with tenant isolation and a type-safe API from database to screen.
- **Stack:** Next.js, tRPC, Prisma, PostgreSQL

### Web and commerce

#### Manufacturer website

- **Use case:** Win and serve industrial buyers worldwide: product catalogue, content, enquiries and search visibility.
- **Problem:** Buyers search in many languages, content editors need to publish without a deploy, and the site must be found.
- **What I built:** A React site with a built-in CMS, server-side prerendering for search engines, multiple language versions (including right-to-left Arabic) through a lightweight translator, structured data, privacy-friendly analytics through a first-party path, a daily backup with an off-site copy and object storage for uploads.
- **Stack:** React, Vite, Node.js, SQLite, JSON-LD, Cloudflare R2, Umami

#### Regional market site

- **Use case:** A dedicated site and quote flow for the Australian market.
- **Problem:** The Australian market needed its own domain and a simple quote request, feeding the same enquiry pipeline as every other market.
- **What I built:** A separate Next.js site. Its quote form posts to the main CMS over the internal network, so every enquiry lands in one place.
- **Stack:** Next.js 16, Node.js, Cloudflare DNS, Docker

#### Interactive product configurator

- **Use case:** Let staff pick a fitting type and each end connection, then generate the drawings for it.
- **Problem:** Producing drawings for each variant by hand from a dimensions spreadsheet is slow and error-prone.
- **What I built:** A staff-only tool that applies the sizing rules from the engineering design table and produces PDF drawings plus STEP CAD files for the assembly and each part, bundled in a ZIP. Access uses one-time email codes.
- **Stack:** Node.js, spreadsheet-driven rules, PDF and STEP generation

#### Online payments

- **Use case:** Take card payments for any amount from business customers, with their tax details captured at checkout.
- **Problem:** Customers needed a quick way to pay an arbitrary invoice amount online.
- **What I built:** A standalone merchant-hosted checkout on a payment gateway. It was tested in sandbox first, then switched to live.
- **Stack:** Node.js, SQLite, PayU, Docker

### AI and automation

#### Customer messaging platform

- **Use case:** One shared inbox for customer chats, with an AI assistant that answers first and hands over to a person.
- **Problem:** Customer conversations were spread across tools, replies were slow and the data sat with a paid vendor.
- **What I built:** A self-hosted shared inbox (an open-source support platform extended by me) connected to WhatsApp, with a Claude-based assistant, replacing a paid SaaS for cost, answer quality and data ownership. It also has an email-campaign module with segments, scheduled sends and an AI writing helper.
- **Stack:** Ruby on Rails, Sidekiq, PostgreSQL, WhatsApp gateway API, Claude API, Docker

#### Lead capture and auto-reply

- **Use case:** Turn enquiries from B2B marketplaces, the website and LinkedIn into WhatsApp conversations quickly.
- **Problem:** Leads arrive in several places and can wait too long, and there is no point auto-messaging someone who is already talking to the team.
- **What I built:** A small service that receives each enquiry, waits a set time, checks whether the buyer has already messaged, and sends a reply only if they have not.
- **Stack:** Node.js (no dependencies), SQLite, webhooks

#### AI content pipeline

- **Use case:** Publish useful, accurate blog content every day without a writer in the loop.
- **Problem:** Regular, accurate content is time-consuming, and AI text can drift into claims the company cannot back up.
- **What I built:** A daily job that picks a topic from keyword research, skips topics already covered, reads the top search results, drafts from an approved fact sheet, runs automated SEO and quality checks and publishes through a webhook. Backlink research runs daily and a Search Console report weekly.
- **Stack:** Python, Claude, Semrush data, Google Search Console, cron

#### Inbox management

- **Use case:** Triage and draft replies for a busy shared inbox.
- **Problem:** A busy shared inbox needs sorting and drafting, and sending message content to an outside AI provider was not acceptable.
- **What I built:** A self-hosted AI inbox assistant wired to a language model running on company hardware, so message content stays inside the company.
- **Stack:** Next.js, Google APIs, self-hosted LLM, Docker

### Infrastructure and security

#### Self-hosted platform

- **Use case:** Run every service on infrastructure the company owns, with predictable cost and full control of data.
- **Problem:** Many tools each need hosting, TLS, backups and monitoring, and they have to be run consistently.
- **What I built:** Containerised services behind a reverse proxy with automatic TLS and Cloudflare in front. Deployments are automated and databases are backed up daily with integrity checks, local retention and an off-site copy. File-integrity monitoring, a hardened firewall, disk alerts and a central secrets vault round it out.
- **Stack:** Docker Swarm, Dokploy, Traefik, Cloudflare, Linux, Bash, cron

#### Identity, files and mail

- **Use case:** One sign-in for staff, private document storage and company email.
- **Problem:** Staff needed one secure sign-in, private document storage and company email without relying on consumer services.
- **What I built:** A central identity provider with passwordless email-code sign-in that other apps use over OIDC, private file sharing with in-browser document editing, and a self-hosted mail server with webmail.
- **Stack:** Authentik, Nextcloud, OnlyOffice, Stalwart, Roundcube, OIDC

### Products

#### Email-sending SaaS

- **Use case:** A subscription product for sending email through a person's existing Gmail mailboxes.
- **Problem:** Sending through mailboxes people already use keeps messages coming from the sender's own address.
- **What I built:** A web app and API for connecting mailboxes and sending through them.
- **Stack:** Gmail API, web application

#### GCSE revision platform

- **Use case:** A free study resource for GCSE students.
- **Problem:** Students should not have to pay for good revision material.
- **What I built:** A free revision site that students can use without an account.
- **Stack:** Web application

<img src="bp2-divider.svg" alt="" width="100%">

## Stack

<img src="bp2-stack.svg" alt="Schedule of tools. Languages: Python, TypeScript, JavaScript, Go, SQL. Frontend: React, SvelteKit, Next.js, Vite, Tauri. Backend: FastAPI, Django, Node.js, Fiber, tRPC. Data: PostgreSQL, MySQL, MongoDB, SQLite, Prisma. AI: LLM APIs, prompt and tool design, coding agents. Infrastructure: Docker, Swarm, Traefik, Cloudflare, Linux, CI/CD." width="100%">

## How I work

<img src="bp2-process.svg" alt="How I work, in five stages: brief, draft, build, release, maintain." width="100%">

- **Talk to the people who use it first.** The best requirements come from the person doing the job.
- **Data model before screens.** A sound schema saves months later.
- **Small changes, reviewed.** Branch, pull request, review, merge.
- **Test what can break.** Sign-in flows and data migrations get end-to-end checks.
- **Accessible by default.** Semantic HTML, keyboard operation, contrast and reduced-motion support, aimed at WCAG AA.
- **Operate what I ship.** Backups, monitoring and a rollback path from the start.

<img src="bp2-divider.svg" alt="" width="100%">

## Get in touch

<a href="https://ethanpereira3.github.io/personal-site/"><img src="bp2-contact.svg" alt="Contact block. Portfolio: ethanpereira3.github.io/personal-site. Code: github.com/EthanPereira3. Role: full-stack developer at Advanced Fluro." width="100%"></a>
