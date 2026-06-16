---
title: API Endpoints
tags:
  - backend
  - api
---

# API Endpoints

The Express 5 HTTP surface. The backend is a thin layer over
[[database-functions|Postgres functions]].

## Template

| Method | Route | Purpose | DB function | Auth |
| ------ | ----- | ------- | ----------- | ---- |
| GET    | `/...` | ...    | `...`       | ...  |

## Listings

| Method | Route | Purpose | DB function | Auth |
| ------ | ----- | ------- | ----------- | ---- |
| GET | `/listings` | Browse + search (paginated) | `get_listings_paginated` | public |

> Fill in remaining endpoints as you document them. See [[pipelines]] for full traces.
