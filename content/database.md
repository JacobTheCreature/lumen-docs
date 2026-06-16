---
title: Database
tags:
  - database
---

# Database

PostgreSQL. Schema, tables, and enums. Business logic lives in
[[database-functions|stored functions]].

## Enums

Standardized values, kept in sync across **all** layers (DB, backend, frontend):

### `condition`
- `New`
- `Used - Like New`
- `Used - Good`
- `Used - Fair`

### `status` (lowercase)
- `active`
- `sold`
- `pending`
- `deleted`
- `rejected`
- `expired`

> [!warning]
> These values are mirrored in the Express layer and the Angular frontend.
> Changing one means changing all three.

## Tables

> Document each table here: columns, types, constraints, relationships.
