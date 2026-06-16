---
title: Database Functions
tags:
  - database
  - business-logic
---

# Database Functions

Postgres **stored functions** hold most of Lumen's business logic. The
[[api-endpoints|Express layer]] mostly validates input and calls these.

## Template

> Copy for each function.

### `function_name(args)`

- **Purpose** —
- **Arguments** —
- **Returns** —
- **Tables touched** — links into [[database]]
- **Called by** — which [[api-endpoints|endpoint(s)]]

## `get_listings_paginated(...)`

- **Purpose** — powers both **browse** and **search** of listings (single function — do not split)
- **Returns** — a paginated set of listings
- **Called by** — `GET /listings` ([[api-endpoints]])
- **Pipeline** — see [[pipelines#Example Browse search listings]]
