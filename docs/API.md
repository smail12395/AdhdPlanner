# API overview

All authenticated endpoints require `Authorization: Bearer <access-token>`.

## Authentication

- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/refresh`
- `POST /api/v1/auth/logout`
- `POST /api/v1/auth/logout-all`
- `GET /api/v1/auth/me`
- `POST /api/v1/auth/google`
- `GET /api/v1/auth/google/start`
- `GET /api/v1/auth/google/callback`
- `GET /api/v1/auth/google/config`

## Profile

- `GET /api/v1/users/me`
- `PATCH /api/v1/users/me`
- `PATCH /api/v1/users/me/preferences`
- `PATCH /api/v1/users/me/password`
- `DELETE /api/v1/users/me`

## Tasks and planner

- `GET /api/v1/tasks`
- `POST /api/v1/tasks`
- `GET /api/v1/tasks/:id`
- `PATCH /api/v1/tasks/:id`
- `DELETE /api/v1/tasks/:id`
- `POST /api/v1/tasks/:id/skip`
- `POST /api/v1/tasks/:id/reschedule`
- `POST /api/v1/tasks/recurring/generate`

`GET /api/v1/tasks` supports `search`, `status`, `priority`, `category`,
`dueFrom`, `dueTo`, `sort`, `page`, `limit`, and `includeMeta=true`.
When `includeMeta=true`, the response includes `data` and pagination metadata:

```json
{
  "data": [],
  "meta": {
    "total": 0,
    "page": 1,
    "limit": 20,
    "totalPages": 0
  }
}
```
- `GET /api/v1/planner/today`
- `GET /api/v1/planner/week`
- `GET /api/v1/planner/recovery`

## Brain Dump inbox

- `GET /api/v1/inbox`
- `POST /api/v1/inbox`
- `PATCH /api/v1/inbox/:id`
- `DELETE /api/v1/inbox/:id`
- `POST /api/v1/inbox/:id/convert`

Inbox items support `search`, `status`, `limit`, and `page` query parameters.
Conversion creates a user-owned task and marks the inbox item processed.

## Time blocks

- `GET /api/v1/time-blocks?from=<ISO>&to=<ISO>`
- `POST /api/v1/time-blocks`
- `PATCH /api/v1/time-blocks/:id`
- `DELETE /api/v1/time-blocks/:id`

Time blocks require `startAt < endAt`. Overlapping blocks return HTTP 409.
When `taskId` is supplied, it must belong to the authenticated user.

## Recurrence

Recurring task templates use `recurrence.frequency`, `interval`, `weekdays`,
`startDate`, and optional `endDate`. `POST /tasks/recurring/generate` accepts
`from` and `to` ISO timestamps and uses the authenticated user's timezone.
Occurrence generation is idempotent through a unique user/series/date key.

Use `PATCH /api/v1/tasks/:id?scope=series` to edit a recurring series or
`scope=occurrence` for one occurrence.

All personal resources are scoped by the authenticated user. Browser cookie
authentication uses a CSRF token header (`X-CSRF-Token`) for mutations.

## Request IDs and errors

Clients may send `X-Request-ID`; otherwise the server creates one and returns
it in `X-Request-ID` and the JSON response. Error responses use:

```json
{
  "error": "Validation failed",
  "code": "VALIDATION_ERROR",
  "details": [{ "path": "title", "message": "..." }],
  "requestId": "..."
}
```

Do not log passwords, access tokens, refresh tokens, cookies, or secrets.
