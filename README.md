# LIU WEI

**Software Engineer**

Senior backend engineering · SaaS architecture · production systems

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:020617,55:0369A1,100:082F49&section=header&text=LIU%20WEI&fontSize=68&fontColor=F8FAFC&fontAlignY=32&desc=SOFTWARE%20ENGINEER&descSize=18&descAlignY=52&animation=fadeIn" width="100%" alt="LIU WEI, software engineer" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=760&height=40&lines=Building+Scalable+Backend+Systems;Engineering+SaaS+Products;Python+Backend+%26+Full-Stack+Development;AI+Agent+%26+Automation+Engineering" alt="Building scalable backend systems, engineering SaaS products, Python backend and full-stack development, AI agent and automation engineering" />
</p>

<p align="center">
  <a href="https://feados.com">feados.com</a>
  &nbsp;·&nbsp;
  <a href="https://theliuwei.com">theliuwei.com</a>
  &nbsp;·&nbsp;
  <a href="mailto:theliuwei@mail.com">theliuwei@mail.com</a>
  <br/>
  <img src="https://komarev.com/ghpvc/?username=theliuwei&color=0369A1&style=flat-square&label=profile+views" alt="Profile views for theliuwei" />
</p>

I ship business systems in Python. The boundary I take is the service itself: the data model, the API, what happens when a dependency fails, and how the system is deployed. The live product is [Feados](https://feados.com). The public code you can open today is [Achievers](https://github.com/theliuwei/backend).

## Stack

Icons are a map. The names under them are the readable fallback.

**Backend engineering**

<p>
  <img src="https://skillicons.dev/icons?i=py,fastapi,django,postgres,mysql,redis&perline=6" alt="Python, FastAPI, Django, PostgreSQL, MySQL, Redis" />
</p>

Python · FastAPI · Django · PostgreSQL · MySQL · Redis

**Frontend engineering**

<p>
  <img src="https://skillicons.dev/icons?i=react,ts,js&perline=3" alt="React, TypeScript, JavaScript" />
</p>

React · TypeScript · JavaScript

**Infrastructure**

<p>
  <img src="https://skillicons.dev/icons?i=docker,linux&perline=2" alt="Docker, Linux" />
</p>

Docker · Linux

Rust, Vue, Kubernetes, MCP, and RPA are not on this page. The public repositories and the WebPilot tree do not show them.

## Selected systems

<table>
<tr>
<td width="50%" valign="top">

<a href="https://feados.com">
<img src="https://capsule-render.vercel.app/api?type=rect&height=118&color=0:020617,100:0369A1&text=Feados&fontColor=F8FAFC&fontSize=36&desc=Global%20B2B%20SaaS&descSize=16&descAlignY=72" width="100%" alt="Feados, global B2B SaaS" />
</a>

### Feados

Multi-market export product. Independent sites, inquiries, and quotes.

**Problem.** An export team runs more than one market, with its own site, currency, and inquiry flow.

**Engineering.** I took it from the product definition through backend, admin, storefront, and deployment. Tenant isolation, webhook handling, and draft-only model output are written up on the site.

**Code.** The whole application is not in one public repository. The shared library is [feados-common](https://github.com/theliuwei/feados-common): SQLAlchemy base, snowflake ids, soft delete, and FastAPI exception handlers.

**Link.** [feados.com](https://feados.com)

</td>
<td width="50%" valign="top">

<img src="https://capsule-render.vercel.app/api?type=rect&height=118&color=0:020617,100:0E7490&text=WebPilot&fontColor=F8FAFC&fontSize=36&desc=Browser%20automation&descSize=16&descAlignY=72" width="100%" alt="WebPilot, browser automation" />

### WebPilot

Browser automation service. Not published.

**Problem.** Run a saved browser workflow on a schedule, then keep the execution, artifacts, and billing traceable.

**Engineering.** FastAPI, Celery, Playwright, PostgreSQL, Redis. Workflow graph, schedules, workspace tokens, notification providers, and a signed billing webhook. Tests cover billing, URL policy, and the public API.

**Constraint.** The tree is local. There is no git remote, so this card has no repository link. It does not count as public evidence until it is pushed.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/theliuwei/backend">
<img src="https://opengraph.githubassets.com/1/theliuwei/backend" width="100%" alt="Achievers backend repository preview" />
</a>

### Achievers backend

Foreign-trade SaaS API. This is the public backend.

**Problem.** Products, orders, customers, translations, and tenant data in one API, with role checks.

**Engineering.** Django 6, DRF, MySQL, Redis, JWT, RBAC seed, product and category translations.

**Link.** [theliuwei/backend](https://github.com/theliuwei/backend)

</td>
<td width="50%" valign="top">

<a href="https://github.com/theliuwei/storefront">
<img src="https://opengraph.githubassets.com/1/theliuwei/storefront" width="100%" alt="Achievers storefront repository preview" />
</a>

### Achievers storefront and admin

Tenant-facing site, separate from the admin UI.

**Problem.** Each tenant needs a public site without sharing the admin deployment.

**Engineering.** Storefront routes are `/:tenantCode`, with the API proxied to Django. The admin is React, TypeScript, and Vite in [frontend](https://github.com/theliuwei/frontend).

**Links.** [storefront](https://github.com/theliuwei/storefront) · [frontend](https://github.com/theliuwei/frontend)

</td>
</tr>
</table>

## WebPilot request path

```mermaid
flowchart LR
  UI[React admin] --> API[FastAPI]
  API --> DB[(PostgreSQL)]
  API --> Cache[(Redis)]
  API --> Queue[Celery]
  Queue --> Browser[Playwright worker]
```

The admin submits a workflow. The API writes the execution, Celery runs it, and the worker uses a fresh browser context. That path is in the local tree. It is not a public repository yet.

## Operating rules

```text
liuwei@production:~$ cat RULES
1. Tenant data is filtered by default.
2. A webhook is verified, answered quickly, then written once.
3. Model output is a draft. A person confirms a send, a price, or a new product.
4. If the model times out, the business path still returns.
```

Longer versions, with runnable code:

- [AI may draft. A person confirms.](https://theliuwei.com/blog/ai-draft-human-confirm)
- [When the model fails, the business path still returns.](https://theliuwei.com/blog/llm-graceful-degradation)
- [One missing filter leaks every tenant.](https://theliuwei.com/blog/django-multi-tenant-isolation)
- [Stripe webhooks: duplicates, reordering, and yen.](https://theliuwei.com/blog/stripe-webhook-pitfalls)

## Activity

These charts use the GitHub user `theliuwei` only. They are not the engineering argument. The repositories above are.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=theliuwei&theme=github-dark&hide_border=true&ring=38BDF8&fire=38BDF8&currStreakLabel=E2E8F0&sideLabels=94A3B8&dates=94A3B8" />
    <img alt="Contribution streak for theliuwei" src="https://streak-stats.demolab.com?user=theliuwei&theme=default&hide_border=true" />
  </picture>
</p>

GitHub's stats card and the activity-graph service were down when this page was built (HTTP 503 and 402). They are omitted so the page does not show a broken image.
