---
title: API Endpoints
tags:
  - backend
  - api
---

# API Endpoints

The Express 5 HTTP surface (`backend/`). Handlers are thin: they validate input,
then call a [[database-functions|Postgres function]] and shape the result. See
[[architecture]] for the bigger picture and [[pipelines]] for end-to-end traces.

## Conventions

- **Base URL** — `http://localhost:3000` (port from `PORT`, default `3000`).
- **CORS** — allows `CORS_ORIGIN` (default `http://localhost:4200`); methods `GET, POST, PUT, DELETE`.
- **Prefix** — every route below lives under `/api` except the two health checks.
- **Body** — JSON (`express.json()`); responses are always JSON.
- **Response envelope** — every response is wrapped:
  ```json
  { "success": true, "message": "…", "data": {} }
  ```
  On error: `{ "success": false, "error": "…", "message": "…" }`.

> [!warning] No auth yet
> There is **no authentication middleware**. Endpoints that act on behalf of a
> user take `user_id` in the body or query string, and the DB function enforces
> ownership. Replacing this with real auth is a known TODO.

## Status codes

| Code | Meaning |
| ---- | ------- |
| `200` | OK |
| `201` | Created (new listing) |
| `400` | Validation error (missing/invalid field) |
| `403` | Not authorized (not the owner) |
| `404` | Resource / user not found |
| `500` | Unhandled / database error |
| `503` | `/health` only — database unreachable |

---

## Health

| Method | Route | Purpose |
| ------ | ----- | ------- |
| GET | `/` | Liveness — returns name + version |
| GET | `/health` | Runs `SELECT 1`; `503` if the DB is down |

---

## Listings

Source: `backend/routes/listings.ts`.

| Method | Route | Purpose | DB function | Auth (`user_id`) |
| ------ | ----- | ------- | ----------- | ---- |
| POST | `/api/listing` | Create a listing | `create_listing` | body |
| GET | `/api/listings` | Browse + search (paginated) | `get_listings_paginated` | — (optional filter) |
| GET | `/api/listing/:id` | Fetch one listing | `get_listing_by_id` | — |
| PUT | `/api/listing/:id` | Update a listing | `update_listing` | body |
| DELETE | `/api/listing/:id` | Delete (soft by default) | `soft_delete_listing` / `delete_listing` | body |
| GET | `/api/listings/categories/stats` | Count listings per category | `get_listing_counts_by_category` | — |

### POST `/api/listing`

Creates a listing. **Required:** `user_id`, `title`, `price`, `description`,
`condition`, `category`, `location`, and **at least one image**. `tags` defaults
to `[]`, `status` defaults to `active`. `price` must be a non-negative whole number.

```json
// request body
{
  "user_id": 1,
  "title": "Snow tires (set of 4)",
  "price": 200,
  "description": "Lightly used, one Alaska winter.",
  "condition": "Used - Good",
  "category": "Auto Parts",
  "location": "Anchorage",
  "images": ["https://bucket.s3.amazonaws.com/listing-images/uuid.jpg"],
  "tags": ["tires", "winter"],
  "status": "active"
}
```

Returns `201` with the created row in `data`. `404` if `user_id` doesn't exist;
`400` on a missing/empty field. See [[database#Enums|valid condition/status values]].

### GET `/api/listings`

Powers both **browse** and **search** — they share a single DB function
(`get_listings_paginated`); do not split them apart. All params are optional
query-string values.

| Param | Type | Notes |
| ----- | ---- | ----- |
| `user_id` | int | Filter to one seller's listings |
| `exclude_user_id` | int | Hide the viewer's own listings from results |
| `category` | string | |
| `status` | string | Public browse only honors `active` / `sold`; anything else falls back to `active` |
| `condition` | string | |
| `location` | string | |
| `tags` | string | |
| `min_price` / `max_price` | int | Non-negative |
| `search` | string | Full-text term (handled inside the DB function) |
| `page` | int | Default `1` |
| `page_size` | int | Default `20`, clamped to `100` |
| `sort_by` | enum | `created_at` (default), `updated_at`, `price`, `title` |
| `sort_order` | enum | `DESC` (default) or `ASC` |

Returns a **paginated** envelope:

```json
{
  "success": true,
  "data": [ /* listing rows */ ],
  "pagination": {
    "page": 1, "pageSize": 20, "totalCount": 137, "totalPages": 7,
    "hasNextPage": true, "hasPrevPage": false
  }
}
```

### GET `/api/listing/:id`

Returns one listing in `data`, or `404` if not found. `400` if `:id` isn't a valid id.

### PUT `/api/listing/:id`

Partial update — send only the fields you want to change. `user_id` is
**required** (ownership check). `404` if the listing doesn't exist or isn't the
user's; `403` if the DB reports "not authorized"; `400` on a bad `price`.

### DELETE `/api/listing/:id`

Body: `{ "user_id": 1, "hard_delete": false }`.
- Default (**soft**) → `soft_delete_listing` (sets status to `deleted`).
- `hard_delete: true` → `delete_listing` (removes the row permanently).

`404` if nothing was deleted (wrong id or not the owner).

### GET `/api/listings/categories/stats`

Optional `?status=` (default `active`). Returns per-category counts in `data`.

---

## Watchlist

Source: `backend/routes/watchlist.ts`.

| Method | Route | Purpose | DB function | Auth (`user_id`) |
| ------ | ----- | ------- | ----------- | ---- |
| GET | `/api/watchlist?user_id=` | The user's watched listings | `get_user_watchlist` | query (required) |

Returns the joined listing rows for the user's watchlist, ordered by
`watched_at DESC`. `400` if `user_id` is missing/invalid; `404` if the user
doesn't exist.

---

## Images (S3)

Source: `backend/routes/images.ts`. Uploads use **presigned S3 PUT URLs** — the
browser uploads directly to S3, then sends the resulting `fileUrl` back when
creating a listing. Constraints: max **5 MB**; types `image/jpeg`, `image/jpg`,
`image/png`, `image/webp`; stored under the `listing-images/` prefix.

| Method | Route | Purpose |
| ------ | ----- | ------- |
| POST | `/api/images/upload-url` | Get a presigned PUT URL + final `fileUrl` |
| DELETE | `/api/images` | Delete an uploaded image from S3 |
| GET | `/api/images/config` | Upload constraints (for frontend validation) |

### POST `/api/images/upload-url`

```json
// request
{ "mimeType": "image/jpeg", "fileSize": 1048576 }

// response
{
  "success": true,
  "uploadUrl": "https://bucket.s3.amazonaws.com/listing-images/uuid.jpg?X-Amz-...",
  "fileUrl": "https://bucket.s3.amazonaws.com/listing-images/uuid.jpg",
  "key": "listing-images/uuid.jpg",
  "expiresIn": 900
}
```

`500` if S3 isn't configured; `400` on an invalid type or size. The presigned
URL expires in **900 s (15 min)**.

### DELETE `/api/images`

Body `{ "fileUrl": "…" }`. Validates the URL belongs to this bucket (`400`
otherwise), then deletes the object. Used when a user removes an image before
the listing is created.

### GET `/api/images/config`

Returns `maxFileSize`, `maxFileSizeMB`, `allowedMimeTypes`, `allowedExtensions`
so the frontend can validate before requesting an upload URL.

---

## Related

- [[database-functions]] — every endpoint maps to one of these.
- [[pipelines]] — full UI → HTTP → DB → response traces.
- [[database]] — table shapes and the condition/status enums.
