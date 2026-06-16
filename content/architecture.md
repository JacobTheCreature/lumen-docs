---
title: Architecture
tags:
  - architecture
---

# Architecture

Lumen is a **3-tier web application**.

```
┌──────────────┐     HTTP/JSON     ┌──────────────┐     SQL      ┌──────────────┐
│  Angular 21  │ ───────────────▶  │  Express 5   │ ──────────▶  │  PostgreSQL  │
│  (frontend)  │ ◀───────────────  │  (backend)   │ ◀──────────  │  + functions │
└──────────────┘                   └──────────────┘              └──────────────┘
```

- **Frontend** — Angular 21 SPA. See [[ui]].
- **Backend** — Express 5 REST API. Thin layer that mostly calls into Postgres. See [[api-endpoints]].
- **Database** — PostgreSQL. Business logic lives in [[database-functions|stored functions]]; the Express layer largely orchestrates calls to them.

## Related

- [[pipelines]] — concrete request → response traces through all three tiers.
