---
title: Lumen Documentation
tags:
  - moc
---

# Lumen Docs

Internal documentation for **Lumen** — an Alaska marketplace / classifieds web app.

## Map of Content

- [[architecture|Architecture]] — the 3-tier stack and how the pieces fit
- [[pipelines|Full-Stack Pipelines]] — request → response walkthroughs
- [[api-endpoints|API Endpoints]] — the Express 5 HTTP surface
- [[database|Database]] — schema, tables, enums
- [[database-functions|Database Functions]] — Postgres stored functions (the business logic)
- [[ui|UI]] — Angular 21 frontend components & conventions

## Stack at a glance

| Tier     | Tech         |
| -------- | ------------ |
| Frontend | Angular 21   |
| Backend  | Express 5    |
| Database | PostgreSQL   |

> [!note] Where logic lives
> Most business logic in Lumen lives in **Postgres stored functions**, not the
> Express layer. See [[database-functions]].
