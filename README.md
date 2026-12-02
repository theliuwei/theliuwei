<img src="hero.png" width="100%" alt="Liu Wei. Software engineer. Nanjing. Backend systems for multi-tenant products." />

[theliuwei.com](https://theliuwei.com) &nbsp;&nbsp;·&nbsp;&nbsp; [feados.com](https://feados.com) &nbsp;&nbsp;·&nbsp;&nbsp; [github.com/theliuwei](https://github.com/theliuwei)

## Profile

Seven years of production backend work, and five years in rail manufacturing before that. The software work includes a live multi-tenant SaaS product, a public trade API, a bank points system, and semiconductor test-platform delivery.

The job is the service boundary: data model, API, failure behavior, and deployment. Model output stays a draft. A timed-out model does not take down the business call.

Tenant rows are filtered by default. Webhooks are verified, then written once. One person owns the path from schema to production.

Python · Django · FastAPI · PostgreSQL · MySQL · Redis · React · TypeScript · Next.js · Docker

## Feados

A live multi-market trade product. Exporters run more than one market site from one catalog, then handle inquiries, quotes, and proforma invoices.

I took it from definition through backend, admin, storefront, and deployment. The live application is not one public repository.

Shared tables keep one tenant out of another tenant's rows. Custom domains resolve through a Redis route snapshot. Money uses Decimal. An order stores the FX rate from the moment it was priced. Rate lookup falls through cache, then a live source, then a static table.

AI drafts site copy, inquiry summaries, outreach, and negotiation notes. Sending, repricing, and creating a product are separate confirmed actions. A model timeout uses the rule path and does not fail the business call.

[feados.com](https://feados.com)

The public library is [feados-common](https://github.com/theliuwei/feados-common): SQLAlchemy base, snowflake ids, soft delete, and FastAPI exception handlers. It is not the live Django application.

Django · DRF · Celery · PostgreSQL · Redis · React · Next.js · Docker

## WebPilot

A browser workflow runner. Save a workflow, run it now or on a schedule, and keep the execution, artifacts, and billing record.

Each run gets a new browser context. Cookies are not reused. Navigation is refused for localhost, private networks, and cloud metadata addresses. A paid plan changes only after the billing notification signature checks out. An empty Stripe key does not treat the success page as payment. Input text is encrypted at rest. Execution logs store `[redacted]`.

The code is local. The API, worker, and React admin exist in that tree.

FastAPI · Celery · Playwright · PostgreSQL · Redis · Docker

## Achievers

A public trade API. Products, orders, customers, translations, and roles. The tenant site is a separate deployment from the admin. Storefront routes are `/:tenantCode`. `/api` is proxied to Django.

[backend](https://github.com/theliuwei/backend) &nbsp;&nbsp;·&nbsp;&nbsp; [frontend](https://github.com/theliuwei/frontend) &nbsp;&nbsp;·&nbsp;&nbsp; [storefront](https://github.com/theliuwei/storefront)

Django 6 · DRF · MySQL · Redis · JWT · React · TypeScript · Vite

## Notes

[AI may draft. A person confirms.](https://theliuwei.com/blog/ai-draft-human-confirm)

[When the model fails, the business path still returns.](https://theliuwei.com/blog/llm-graceful-degradation)

[One missing filter leaks every tenant.](https://theliuwei.com/blog/django-multi-tenant-isolation)

[Stripe webhooks: duplicates, reordering, and yen.](https://theliuwei.com/blog/stripe-webhook-pitfalls)

[theliuwei.com](https://theliuwei.com) &nbsp;&nbsp;·&nbsp;&nbsp; theliuwei@mail.com
