<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=IBM+Plex+Mono&size=14&duration=2200&pause=1600&color=FF5500&center=true&vCenter=true&width=760&height=22&lines=SYS+STATUS+%2F+NOMINAL;OPERATOR+%2F+LIU+WEI;DOMAIN+%2F+BACKEND+SYSTEMS" alt="System status nominal. Operator Liu Wei. Domain: backend systems." />

# LIU WEI

**SOFTWARE ENGINEER**

`BACKEND SYSTEMS` &nbsp;/&nbsp; `SAAS ARCHITECTURE` &nbsp;/&nbsp; `AI ENGINEERING`

---

`OPERATOR: LIU WEI` &nbsp;·&nbsp; `LOC: NANJING` &nbsp;·&nbsp; `WEB:` [theliuwei.com](https://theliuwei.com) &nbsp;·&nbsp; `PRODUCT:` [feados.com](https://feados.com)

</div>

## 00 / ENGINEERING PROFILE

Software engineer with 7 years of production backend work, and 5 years in rail manufacturing before that. The software work includes a live multi-tenant SaaS product, a public trade API, a bank points system, and semiconductor test-platform delivery.

The job I take is the service boundary: data model, API, failure behavior, and deployment. Model output stays a draft. A timed-out model does not take down the business call.

- **Core focus:** multi-tenant SaaS, async workers, browser workflows, and LLM calls with a rule fallback.
- **Rules:** tenant rows filtered by default, webhooks verified then written once, and one person owning the path from schema to production.

## 01 / TECHNICAL CAPABILITY MATRIX

<table>
  <tr>
    <td width="33%" valign="top">
      <code>01 / BACKEND ENGINEERING</code><br/><br/>
      <strong>Python</strong> · <strong>FastAPI</strong> · <strong>Django</strong><br/>
      <strong>PostgreSQL</strong> · <strong>MySQL</strong> · <strong>Redis</strong><br/><br/>
      <sub>DRF, Celery, relational schema, Decimal money, Redis routing snapshots.</sub>
    </td>
    <td width="34%" valign="top">
      <code>02 / SOFTWARE ARCHITECTURE</code><br/><br/>
      <strong>SaaS</strong> · <strong>Multi-tenancy</strong><br/>
      <strong>API design</strong> · <strong>Webhooks</strong><br/><br/>
      <sub>Shared-table tenant filters, RBAC, idempotent payment notifications.</sub>
    </td>
    <td width="33%" valign="top">
      <code>03 / FRONTEND ENGINEERING</code><br/><br/>
      <strong>React</strong> · <strong>TypeScript</strong><br/>
      <strong>Next.js</strong><br/><br/>
      <sub>Merchant console and tenant storefront. Public admin is Vite. Feados storefront is Next.js.</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <code>04 / INFRASTRUCTURE</code><br/><br/>
      <strong>Docker</strong> · <strong>Linux</strong><br/><br/><br/>
      <sub>Compose for the local automation stack. Caddy in front of WebPilot. Cloudflare Pages for the Feados marketing site.</sub>
    </td>
    <td width="34%" valign="top">
      <code>05 / AI ENGINEERING</code><br/><br/>
      <strong>LLM calls</strong> · <strong>Automation</strong><br/><br/><br/>
      <sub>Structured JSON, rule fallback, per-tenant quota, masked audit log. Browser steps run in a worker, not in the request.</sub>
    </td>
    <td width="33%" valign="top">
      <code>06 / VERIFICATION</code><br/><br/>
      <strong>pytest</strong> · <strong>Playwright</strong><br/><br/><br/>
      <sub>Feados backend tests and storefront e2e. WebPilot tests cover billing, URL policy, and the public API.</sub>
    </td>
  </tr>
</table>

Rust, Vue, Kubernetes, GitHub Actions, and MCP are not in this matrix. The public repositories and the WebPilot tree do not show them.

## 02 / SELECTED ENGINEERING PROJECTS

### `SYS-01` &nbsp; FEADOS — global B2B SaaS

| Attribute | Specification |
| --- | --- |
| **Classification** | Multi-market B2B trade product |
| **Implementation status** | `PRODUCTION` — site is live. Full source is not one public repository. |
| **Reference** | [feados.com](https://feados.com) · [theliuwei.com](https://theliuwei.com) |
| **Stack** | `Python` `Django / DRF` `Celery` `PostgreSQL` `Redis` `React` `Next.js` `Docker` |

**System overview**

Exporters run more than one market site from one catalog, then handle inquiries, quotes, and proforma invoices. I took the product from definition through backend, admin, storefront, and deployment. No customer count or revenue is published.

**Engineering challenges**

- Shared tables still have to keep one tenant out of another tenant's rows. Custom domains resolve through a Redis route snapshot.
- Money uses Decimal. An order stores the FX rate from the moment it was priced. Rate lookup falls through cache, then a live source, then a static table.
- AI drafts site copy, inquiry summaries, outreach, and negotiation notes. Sending, repricing, and creating a product are separate confirmed actions. A model timeout uses the rule path and does not fail the business call.

**System architecture**

```text
+------------------------------------------------------------------+
|  STOREFRONT                         MERCHANT CONSOLE             |
|  Next.js                            React                        |
+-------------------------------+----------------------------------+
                                |  HTTPS
                                v
+------------------------------------------------------------------+
|  Django / DRF                                                    |
|  tenant filter on shared tables          RBAC                    |
|       |                    |                    |                |
|       v                    v                    v                |
|  inquiry / quote      Stripe webhook      AI draft + rules      |
+-------------------------------+----------------------------------+
                                |
              +-----------------+------------------+
              v                                    v
     PostgreSQL                          Redis + Celery
```

**Public code.** [feados-common](https://github.com/theliuwei/feados-common) is the shared library only: SQLAlchemy base, snowflake ids, soft delete, and FastAPI exception handlers. It is not the live Django application.

---

### `SYS-02` &nbsp; WEBPILOT — web automation

| Attribute | Specification |
| --- | --- |
| **Classification** | Browser workflow runner |
| **Implementation status** | `LOCAL` — no git remote, no public repository |
| **Reference** | None until the tree is pushed |
| **Stack** | `Python` `FastAPI` `Celery` `Playwright` `PostgreSQL` `Redis` `Docker` |

**System overview**

Save a browser workflow, run it now or on a schedule, and keep the execution, artifacts, and billing record. The API, worker, and React admin exist in a local tree.

**Engineering challenges**

- Each run gets a new browser context. Cookies are not reused. Navigation is refused for localhost, private networks, and cloud metadata addresses.
- A paid plan changes only after the billing notification signature checks out. An empty Stripe key does not treat the success page as payment.
- Input text is encrypted at rest. Execution logs store `[redacted]`.

**System architecture**

```text
+------------------------------------------------------------------+
|  React admin          schedules           REST API               |
+-------------------------------+----------------------------------+
                                v
+------------------------------------------------------------------+
|  FastAPI                                                         |
|  workspace token · URL policy · idempotency key                  |
|  Redis queue                                                     |
+-------------------------------+----------------------------------+
                                v
+------------------------------------------------------------------+
|  Celery worker · Playwright · one browser context per execution  |
|  traces and artifacts · PostgreSQL                               |
+------------------------------------------------------------------+
```

There is no repository link. This block is not public evidence until the code is pushed.

---

### `SYS-03` &nbsp; ACHIEVERS — public trade API

| Attribute | Specification |
| --- | --- |
| **Classification** | Foreign-trade SaaS, public code |
| **Implementation status** | `PUBLIC` — three repositories a reviewer can open |
| **Reference** | [backend](https://github.com/theliuwei/backend) |
| **Stack** | `Django 6` `DRF` `MySQL` `Redis` `JWT` `React` `TypeScript` `Vite` |

**System overview**

Products, orders, customers, translations, and roles. The tenant site is a separate deployment from the admin. Storefront routes are `/:tenantCode`. `/api` is proxied to Django.

**Links.** [backend](https://github.com/theliuwei/backend) · [frontend](https://github.com/theliuwei/frontend) · [storefront](https://github.com/theliuwei/storefront)

<a href="https://github.com/theliuwei/backend"><img src="https://opengraph.githubassets.com/1/theliuwei/backend" width="100%" alt="Preview of the Achievers backend repository" /></a>

## 03 / MISSION CONTROL

Account `theliuwei`. Commit history is not the engineering argument.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=theliuwei&theme=dark&hide_border=true&background=0D1117&ring=FF5500&fire=FF5500&currStreakNum=F0F6FC&currStreakLabel=8B949E&sideNums=F0F6FC&sideLabels=8B949E&dates=6E7681" />
    <img alt="Contribution streak for theliuwei" src="https://streak-stats.demolab.com?user=theliuwei&theme=default&hide_border=true" />
  </picture>
</p>

| Panel | State |
| --- | --- |
| Contribution streak | Shown. User `theliuwei`. |
| Stats card | Not embedded. Host returned HTTP 503. |
| Language chart | Not embedded. Host returned HTTP 503. |
| Activity graph | Not embedded. Host returned HTTP 402. |

Index: [github.com/theliuwei](https://github.com/theliuwei)

## 04 / TECHNICAL NOTES

- [AI may draft. A person confirms.](https://theliuwei.com/blog/ai-draft-human-confirm)
- [When the model fails, the business path still returns.](https://theliuwei.com/blog/llm-graceful-degradation)
- [One missing filter leaks every tenant.](https://theliuwei.com/blog/django-multi-tenant-isolation)
- [Stripe webhooks: duplicates, reordering, and yen.](https://theliuwei.com/blog/stripe-webhook-pitfalls)

---

`END OF SPECIFICATION` &nbsp;//&nbsp; [github.com/theliuwei](https://github.com/theliuwei) &nbsp;·&nbsp; [theliuwei.com](https://theliuwei.com) &nbsp;·&nbsp; theliuwei@mail.com
