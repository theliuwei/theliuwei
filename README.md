<img src="header.png" width="100%" alt="Title block for Liu Wei, software engineer, Nanjing. Backend systems, SaaS architecture, AI engineering." />

## 1 &nbsp; Overview

Software engineer with 7 years of production backend work, and 5 years in rail manufacturing before that. The software work includes a live multi-tenant SaaS product, a public trade API, a bank points system, and semiconductor test-platform delivery.

The work is the service boundary.

| Boundary | Specification |
| --- | --- |
| Data model | Tenant rows are filtered by default. |
| API | Model output stays a draft. |
| Failure | A timed-out model uses the rule path and does not fail the business call. |
| Webhooks | Verified, then written once. |
| Deployment | One person owns the path from schema to production. |

## 2 &nbsp; Capability

| Area | Implementation |
| --- | --- |
| Language | Python, TypeScript |
| Services | Django, DRF, FastAPI, Celery |
| Data | PostgreSQL, MySQL, Redis |
| Clients | React, Next.js |
| Runtime | Docker, Linux |
| Verification | pytest, Playwright |

## 3 &nbsp; Systems

### 3.1 &nbsp; Feados

Exporters run more than one market site from one catalog, then handle inquiries, quotes, and proforma invoices. I took the product from definition through backend, admin, storefront, and deployment.

| Item | Specification |
| --- | --- |
| Status | Live. [feados.com](https://feados.com). The application is not one public repository. |
| Tenancy | Shared tables keep one tenant out of another tenant's rows. Custom domains resolve through a Redis route snapshot. |
| Money | Decimal. An order stores the FX rate from the moment it was priced. Rate lookup falls through cache, then a live source, then a static table. |
| Model | Drafts site copy, inquiry summaries, outreach, and negotiation notes. Sending, repricing, and creating a product are separate confirmed actions. |
| Failure | A model timeout uses the rule path and does not fail the business call. |
| Public code | [feados-common](https://github.com/theliuwei/feados-common): SQLAlchemy base, snowflake ids, soft delete, and FastAPI exception handlers. Not the live Django application. |
| Stack | Python, Django / DRF, Celery, PostgreSQL, Redis, React, Next.js, Docker |

### 3.2 &nbsp; WebPilot

Save a browser workflow, run it now or on a schedule, and keep the execution, artifacts, and billing record. The API, worker, and React admin exist in a local tree.

| Item | Specification |
| --- | --- |
| Status | Local. No public repository. |
| Isolation | Each run gets a new browser context. Cookies are not reused. |
| URL policy | Navigation is refused for localhost, private networks, and cloud metadata addresses. |
| Billing | A paid plan changes only after the billing notification signature checks out. An empty Stripe key does not treat the success page as payment. |
| Data | Input text is encrypted at rest. Execution logs store `[redacted]`. |
| Stack | Python, FastAPI, Celery, Playwright, PostgreSQL, Redis, Docker |

### 3.3 &nbsp; Achievers

Products, orders, customers, translations, and roles. The tenant site is a separate deployment from the admin. Storefront routes are `/:tenantCode`. `/api` is proxied to Django.

| Item | Specification |
| --- | --- |
| Status | Public. Three repositories a reviewer can open. |
| Code | [backend](https://github.com/theliuwei/backend) · [frontend](https://github.com/theliuwei/frontend) · [storefront](https://github.com/theliuwei/storefront) |
| Stack | Django 6, DRF, MySQL, Redis, JWT, React, TypeScript, Vite |

## 4 &nbsp; Notes

1. [AI may draft. A person confirms.](https://theliuwei.com/blog/ai-draft-human-confirm)
2. [When the model fails, the business path still returns.](https://theliuwei.com/blog/llm-graceful-degradation)
3. [One missing filter leaks every tenant.](https://theliuwei.com/blog/django-multi-tenant-isolation)
4. [Stripe webhooks: duplicates, reordering, and yen.](https://theliuwei.com/blog/stripe-webhook-pitfalls)

[theliuwei.com](https://theliuwei.com) &nbsp;·&nbsp; [feados.com](https://feados.com) &nbsp;·&nbsp; theliuwei@mail.com
