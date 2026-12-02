<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=160&color=0:0B1220,100:1E3A8A&section=header&text=Liu%20Wei&fontSize=46&fontColor=ffffff&fontAlignY=35&desc=Backend%20engineer%20%C2%B7%20SaaS%20%C2%B7%20production%20systems&descSize=16&descAlignY=58" alt="Liu Wei, backend engineer" />
</p>

I design and ship business systems in Python. The work I want is owning a service boundary: data model, API, failure behavior, and the path to production. I am not looking for a role that only implements assigned screens.

Targeting senior Python backend and SaaS engineering roles from March 2027.

[feados.com](https://feados.com) · [theliuwei.com](https://theliuwei.com) · theliuwei@mail.com

## What I can be hired for

- Take a B2B product from an empty repository to a running system, including admin, tenant-facing UI, and deployment shape.
- Keep tenant data apart by default, instead of remembering to add a filter in every view.
- Treat payment and webhook handlers as untrusted, repeatable input. Verify the signature, return quickly, and make the write idempotent.
- Put model output in a draft. Sending mail, changing a price, or creating a product stays a separate action that a person confirms.

## Featured work

### [Feados](https://feados.com) — multi-market B2B SaaS, live

Export teams run more than one market site, with inquiries and quotes in different currencies. Feados is that product. I took it from the product definition through backend, admin, storefront, and deployment.

Public code for the shared library, not the whole application:

[theliuwei/feados-common](https://github.com/theliuwei/feados-common)

That package is the FastAPI and SQLAlchemy base: snowflake ids, soft delete, session dependency, and one exception handler. The product itself is larger than this repository. Read the site and the essays below for the system decisions. I do not publish customer counts or revenue.

### [Achievers](https://github.com/theliuwei/backend) — foreign-trade SaaS, public code

This is the public full-stack snapshot. Three repositories:

- [backend](https://github.com/theliuwei/backend) — Django 6 and DRF, MySQL, Redis, JWT, RBAC seed, product and category translations
- [frontend](https://github.com/theliuwei/frontend) — React, TypeScript, Vite admin
- [storefront](https://github.com/theliuwei/storefront) — tenant sites under `/:tenantCode`, API proxied to the backend

Modules in the backend include products, brands, orders, customers, users, regions, and `tenant_registry`. The storefront is deployed separately from the admin. The frontend README is still the Vite template. The application code is in `src/`.

### WebPilot — browser automation, not published

A local FastAPI, Celery, Playwright, PostgreSQL, and Redis system. The tree has execution APIs, a workflow graph, schedules, workspace tokens, notification providers, and Stripe webhook handling with tests around billing, URL policy, and the public API. There is no git remote and no public repository, so this page does not link to code. Until it is public, it cannot carry a hiring review.

## Stack I will defend in an interview

Python, Django, DRF, FastAPI, PostgreSQL, MySQL, Redis, React, TypeScript, Docker.

Rust, Vue, Kubernetes, MCP, and RPA are not listed. They are not what the public repositories, or the WebPilot tree, show.

## Writing

Short essays on decisions, with code that runs:

- [AI may draft, a person confirms](https://theliuwei.com/blog/ai-draft-human-confirm)
- [When the model fails, the business path still returns](https://theliuwei.com/blog/llm-graceful-degradation)
- [One missing filter leaks every tenant](https://theliuwei.com/blog/django-multi-tenant-isolation)
- [Stripe webhooks: duplicates, reordering, and yen](https://theliuwei.com/blog/stripe-webhook-pitfalls)

## GitHub activity

Activity is not the engineering argument. The repositories above are.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=theliuwei&show_icons=true&hide_border=true&include_all_commits=false&theme=github_dark" />
    <img alt="GitHub stats for theliuwei" height="165" src="https://github-readme-stats.vercel.app/api?username=theliuwei&show_icons=true&hide_border=true&include_all_commits=false&theme=default" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=theliuwei&layout=compact&hide_border=true&langs_count=6&theme=github_dark" />
    <img alt="Top languages for theliuwei" height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=theliuwei&layout=compact&hide_border=true&langs_count=6&theme=default" />
  </picture>
</p>
