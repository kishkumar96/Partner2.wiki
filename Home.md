# Partner2 wiki

Partner2 (`climate-dashboard`) is the **Tropical Cyclone Rapid Impact Assessment Tool** for four Pacific countries: Vanuatu (`VU`), Samoa (`WS`), Tonga (`TO`) and the Cook Islands (`CK`). It shows, on one map, what a cyclone may expose (forecast), what it did damage (post-disaster), what could happen in future (planning scenarios) and what past storms did (history).

Live: <https://opmthredds.gem.spc.int/partner2> (one page per country, e.g. `/partner2/cook-islands`).

## Start here

| If you want to… | Read |
|---|---|
| Run the dashboard on your machine | [Getting started](Getting-Started) |
| Understand how the pieces fit | [Architecture](Architecture) |
| Learn the words (event, run, advisory, REF, PDIE, scenario) | [Domain model](Domain-Model) and [Glossary](Glossary) |
| Know where the data comes from and how it is loaded | [Data sources and loading](Data-Sources-and-Loading) |
| Read or add a model output file | [Model outputs (REF and PDIE)](Model-Outputs) |
| Change a screen or a map layer | [Frontend guide](Frontend-Guide) |
| Add a country, set an env var | [Configuration](Configuration) |
| Protect a country with a password, lock a deployment | [Auth and tenancy](Auth-and-Tenancy) |
| Work on the Django API in `middleware/` | [Backend (middleware)](Backend-Middleware) |
| Run or import a cyclone model | [Model runs and runners](Model-Runs-and-Runners) |
| Ship a new build | [Deployment](Deployment) |
| Run tests, pass the hooks | [Testing and quality](Testing-and-Quality) |
| Fix something that is broken | [Troubleshooting](Troubleshooting) |

## The system in one picture

```mermaid
flowchart LR
  SPC[SPC / RSMC Nadi<br/>cyclone tracks] --> API
  RS[RiskScape models<br/>REF and PDIE] -->|result files| API
  API[(Shared Partner API<br/>pacific-disaster-api.spc.int)]
  THREDDS[(THREDDS WMS<br/>gemthreddshpc.spc.int)]
  WASABI[(Wasabi bucket<br/>hazard zarr, scenario losses)]
  subgraph Dashboard [Next.js dashboard]
    PROXY["/api/partner-proxy"] --> UI[Country dashboard<br/>map, tables, charts, PDF]
  end
  API --> PROXY
  THREDDS --> PROXY
  WASABI --> UI
  LOCAL[(public/data<br/>fallback files)] --> UI
```

## Facts that save time

- **The live dashboard reads only the shared API at `pacific-disaster-api.spc.int`**, which Anuj runs. The Django project in `middleware/` is our own copy of that API. Its deployment on opmthredds has a separate database and is **not** where the live dashboard gets its data. See [Data sources](Data-Sources-and-Loading#the-two-partner-apis).
- The server cannot run `next build` (not enough memory). Builds are made on a PC and shipped as an image. See [Deployment](Deployment).
- Dev runs on port **3002**, production on **3112** under the base path **`/partner2`**. Build every URL with `prependBasePath`.
- What is deployed now, what is in progress and what is waiting on others: [`WORKING.md`](https://github.com/kishkumar96/Partner2/blob/integration/ready-to-build/WORKING.md). Read it before you start.

## Other documents in the repo

These pages summarise and link to the detailed documents. They do not replace them:

- [`AGENTS.md`](https://github.com/kishkumar96/Partner2/blob/integration/ready-to-build/AGENTS.md): the condensed guide for coding agents and contributors.
- [`config/README.md`](https://github.com/kishkumar96/Partner2/blob/integration/ready-to-build/config/README.md): the country, event and layer configuration contract.
- [`docs/SHARED_API.md`](https://github.com/kishkumar96/Partner2/blob/integration/ready-to-build/docs/SHARED_API.md): the shared API's shape, quirks and open requests.
- [`docs/HAZARD_CATALOG_ZARR.md`](https://github.com/kishkumar96/Partner2/blob/integration/ready-to-build/docs/HAZARD_CATALOG_ZARR.md): flood-depth zarr store and scenario losses on Wasabi.
- [`docs/EVENT_ARCHITECTURE.md`](https://github.com/kishkumar96/Partner2/blob/integration/ready-to-build/docs/EVENT_ARCHITECTURE.md): why an event aggregates many regional impacts.
- [`middleware/runners/README.md`](https://github.com/kishkumar96/Partner2/blob/integration/ready-to-build/middleware/runners/README.md) and [`STAGING.md`](https://github.com/kishkumar96/Partner2/blob/integration/ready-to-build/middleware/runners/STAGING.md): model runners and their rollout.
- [`DEPLOYMENT.md`](https://github.com/kishkumar96/Partner2/blob/integration/ready-to-build/DEPLOYMENT.md), [`SECURITY.md`](https://github.com/kishkumar96/Partner2/blob/integration/ready-to-build/SECURITY.md), [`SECRETS_MANAGEMENT.md`](https://github.com/kishkumar96/Partner2/blob/integration/ready-to-build/SECRETS_MANAGEMENT.md), [`MONITORING.md`](https://github.com/kishkumar96/Partner2/blob/integration/ready-to-build/MONITORING.md), [`DISASTER_RECOVERY.md`](https://github.com/kishkumar96/Partner2/blob/integration/ready-to-build/DISASTER_RECOVERY.md).

The ~80 `*_CRITIQUE.md` / `*_SUMMARY.md` notes at the repo root are history, not the current design. When they disagree with the code, the code wins.

## Editing these pages

The source of these pages is [`docs/wiki/`](https://github.com/kishkumar96/Partner2/tree/integration/ready-to-build/docs/wiki) in the repo. Change them there, in a reviewed commit, and copy them here. An edit made only in this wiki is overwritten by the next copy.
