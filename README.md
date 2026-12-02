# LIU WEI

**SOFTWARE ENGINEER**

`BACKEND SYSTEMS` · `SAAS ARCHITECTURE` · `AI ENGINEERING`

<img src="https://readme-typing-svg.demolab.com?font=IBM+Plex+Mono&size=15&duration=2400&pause=1400&color=C2410C&center=false&vCenter=true&width=720&height=24&lines=STATUS+%2F+AVAILABLE+FOR+SENIOR+BACKEND+ROLES;FOCUS+%2F+PRODUCTION+SYSTEMS+AND+SERVICE+BOUNDARIES" alt="Status: available for senior backend roles. Focus: production systems and service boundaries." />

---

`LOC` Nanjing · `CONTACT` theliuwei@mail.com · `SITE` [theliuwei.com](https://theliuwei.com) · `PRODUCT` [feados.com](https://feados.com)

I build backend systems that have to keep working after a dependency fails. The record is a live B2B product, a public trade SaaS, and a local automation service that is not on GitHub yet.

---

## 01 / DISCIPLINES

| ID | Discipline | Evidenced in the work below |
| --- | --- | --- |
| 01 | Backend engineering | Python, FastAPI, Django, PostgreSQL, MySQL, Redis |
| 02 | Software architecture | SaaS, multi-tenant data, API design, payment webhooks |
| 03 | Frontend engineering | React, TypeScript, JavaScript |
| 04 | Infrastructure | Docker, Linux |
| 05 | AI engineering | Model output kept as a draft. Browser workflows executed by a worker |

Rust, Vue, Kubernetes, CI/CD, MCP, and RPA are not listed. They are not what the public repositories or the WebPilot tree show.

---

## 02 / SELECTED ENGINEERING PROJECTS

### FEADOS — global B2B SaaS

`STATUS` Live · `CLASS` Product · `SOURCE` Partial

**System overview.** Export teams run more than one market site. Feados is the product for that: sites, inquiries, and quotes. I took it from the product definition through backend, admin, storefront, and deployment.

**Engineering challenges.**

- Keep one tenant from reading another tenant's rows.
- Accept payment notifications that can arrive twice, or out of order.
- Let a model draft text without letting it send mail, change a price, or create a product.

**Architecture.** The running system is described on [theliuwei.com](https://theliuwei.com). The only public code module is a shared library, not the whole product.

**Technology stack.** Python, Django, FastAPI, PostgreSQL, Redis. The public library uses SQLAlchemy and FastAPI.

**Implementation status.** The product is on [feados.com](https://feados.com). [feados-common](https://github.com/theliuwei/feados-common) publishes the shared base: snowflake ids, soft delete, session dependency, and exception handlers. Customer counts and revenue are not published.

**Links.** [feados.com](https://feados.com) · [feados-common](https://github.com/theliuwei/feados-common)

---

### WEBPILOT — web automation

`STATUS` Local tree · `CLASS` Service · `SOURCE` Not published

**System overview.** A person saves a browser workflow, runs it now or on a schedule, and can inspect the execution, artifacts, and billing record.

**Engineering challenges.**

- Do not let the browser call private networks, localhost, or cloud metadata addresses.
- Treat a billing notification as untrusted input. Verify the signature. Apply a paid plan only after that check.
- Keep a fresh browser context per execution. Do not reuse cookies.

**Architecture.**

```mermaid
flowchart LR
  UI[React admin] --> API[FastAPI]
  API --> DB[(PostgreSQL)]
  API --> Cache[(Redis)]
  API --> Queue[Celery]
  Queue --> Worker[Playwright worker]
```

**Technology stack.** Python, FastAPI, Celery, Playwright, PostgreSQL, Redis, Docker Compose. Tests cover billing, URL policy, and the public API.

**Implementation status.** The tree runs locally. There is no git remote. This section has no repository link, and it is not public evidence until the code is pushed.

---

### ACHIEVERS — public trade SaaS

`STATUS` Public repositories · `CLASS` Reference code · `SOURCE` [backend](https://github.com/theliuwei/backend)

This is the system a reviewer can open today.

**System overview.** API, admin, and a separate tenant site for a foreign-trade product: products, orders, customers, translations, and roles.

**Engineering challenges.** Split the public tenant site from the admin. Seed RBAC instead of hand-editing permissions. Keep tenant registry data in its own module.

**Architecture.** The storefront is served apart from the admin. Its pages are `/:tenantCode`. `/api` is proxied to Django.

**Technology stack.** Django 6, DRF, MySQL, Redis, JWT, React, TypeScript, Vite.

**Implementation status.** Three public repositories. The frontend README is still the Vite template. The application is under `src/`.

**Links.** [backend](https://github.com/theliuwei/backend) · [frontend](https://github.com/theliuwei/frontend) · [storefront](https://github.com/theliuwei/storefront)

<a href="https://github.com/theliuwei/backend"><img src="https://opengraph.githubassets.com/1/theliuwei/backend" width="100%" alt="Preview of the Achievers backend repository" /></a>

---

## 03 / OPERATING RULES

```text
DOC  OPS-01
1    Tenant rows are filtered by default.
2    A webhook is verified, answered, then written once.
3    Model text is a draft. A person confirms a send, a price, or a new product.
4    If the model times out, the business call still returns.
```

Written out, with code:

- [AI may draft. A person confirms.](https://theliuwei.com/blog/ai-draft-human-confirm)
- [When the model fails, the business path still returns.](https://theliuwei.com/blog/llm-graceful-degradation)
- [One missing filter leaks every tenant.](https://theliuwei.com/blog/django-multi-tenant-isolation)
- [Stripe webhooks: duplicates, reordering, and yen.](https://theliuwei.com/blog/stripe-webhook-pitfalls)

---

## 04 / ACTIVITY

Account: `theliuwei`. The chart is a record of commits, not a measure of the systems above.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=theliuwei&theme=dark&hide_border=true&background=0A0A0A&ring=C2410C&fire=C2410C&currStreakNum=F5F5F5&currStreakLabel=A3A3A3&sideNums=F5F5F5&sideLabels=A3A3A3&dates=737373" />
    <img alt="Contribution streak for theliuwei" src="https://streak-stats.demolab.com?user=theliuwei&theme=default&hide_border=true" />
  </picture>
</p>

| Panel | State |
| --- | --- |
| Contribution streak | Shown above. User `theliuwei`. |
| GitHub stats card | Not embedded. The host returned HTTP 503 at build time. |
| Language chart | Not embedded. Same host, HTTP 503. |
| Activity graph | Not embedded. The host returned HTTP 402. |

Repository index: [github.com/theliuwei](https://github.com/theliuwei)

---

`END OF FILE`
