---
title: Full-Stack Pipelines
tags:
  - architecture
  - pipeline
---

# Full-Stack Pipelines

End-to-end traces of how a request flows through [[architecture|all three tiers]].
Document one pipeline per feature.

## Template

> Copy this block for each new pipeline.

### <Feature name>

1. **UI** — which component / service initiates the call ([[ui]])
2. **HTTP** — method + route ([[api-endpoints]])
3. **Backend** — Express handler, validation, which DB function it calls
4. **Database** — [[database-functions|stored function]] invoked, tables touched ([[database]])
5. **Response** — shape returned and how the UI renders it

## Example: Browse / search listings

1. **UI** — browse page calls the listings service
2. **HTTP** — `GET /...` with filter/search query params
3. **Backend** — Express handler forwards params to the DB function
4. **Database** — `get_listings_paginated(...)` handles both browse and search in one function
5. **Response** — paginated listings rendered into the grid

> [!tip]
> Browse and search share a single SQL function (`get_listings_paginated`) — they
> are intentionally **not** split apart.
