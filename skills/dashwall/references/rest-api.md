# Dashwall REST API

Use this when the Dashwall MCP tools are **not** available. Same API the MCP server calls, so
everything in `SKILL.md` still applies — you are just holding the credential yourself.

- API base: `https://api.dashwall.io`
- App base: `https://app.dashwall.io` — a board's public display link is
  `https://app.dashwall.io/display/{displayUuid}`

## Authentication

Every endpoint below except the metric webhook takes a bearer credential:

```sh
curl https://api.dashwall.io/api/boards -H "Authorization: Bearer $DASHWALL_API_KEY"
```

- **`dw_…`** — an API key, created on the Agents page of the dashboard.
- **`dwt_…`** — an OAuth access token, if the client ran the OAuth flow instead.

`$DASHWALL_API_KEY` above is an environment variable the **user** sets, from their shell profile
or a gitignored project `.env`. There is no config file to read and no login command to run: if
the variable is empty, the key does not exist yet and only the user can create one. Say so and
stop — do not search the filesystem for a substitute.

Both carry scopes: `boards:read` to look, `boards:write` to change (which implies reading).
Scopes are enforced **by HTTP method**, not per endpoint: every safe method (`GET`, `HEAD`)
needs `boards:read`, and everything else (`POST`, `PATCH`, `PUT`, `DELETE`) needs
`boards:write`. A write attempted with a read-only credential is refused with 403 naming the
permission it would need.

Managing API keys requires a real dashboard session — a key cannot mint another key. Do not
try to bootstrap credentials programmatically.

**The metric webhook takes no credential at all.** The tile's token in the URL is the whole
authentication, which is why that token is worth protecting.

## Boards

| Method | Path | Notes |
|---|---|---|
| `GET` | `/api/boards` | Add `?archived=true` for archived ones |
| `POST` | `/api/boards` | `{"name": "…", "theme": "dark", "accentColor": "#1A56DB"}` |
| `GET` | `/api/boards/{id}` | Board **with its tiles**, including each `webhookToken` |
| `GET` | `/api/boards/{id}/state` | What the wall renders right now — no webhook tokens |
| `PATCH` | `/api/boards/{id}` | Partial: name, theme, accentColor |
| `POST` | `/api/boards/{id}/archive` | Hidden from the dashboard; the display URL keeps working |
| `POST` | `/api/boards/{id}/unarchive` | |
| `DELETE` | `/api/boards/{id}` | Permanent, including tiles and history |

`theme` is `dark` or `light`; `accentColor` is a hex string.

## Tiles

| Method | Path | Notes |
|---|---|---|
| `GET` | `/api/boards/{boardId}/tiles` | |
| `POST` | `/api/boards/{boardId}/tiles` | Returns the new tile **including its `webhookToken`** |
| `GET` | `/api/boards/{boardId}/tiles/{id}` | |
| `PUT` | `/api/boards/{boardId}/tiles/{id}` | **Full replace** — see the warning below |
| `PUT` | `/api/boards/{boardId}/tiles/order` | Reorder the board's tiles |
| `DELETE` | `/api/boards/{boardId}/tiles/{id}` | Removes the tile and its history |
| `GET` | `/api/boards/{boardId}/tiles/{id}/history` | `?limit=` (1–500, default 30), oldest first |
| `GET` | `/api/boards/{boardId}/tiles/{id}/rollups` | `?period=hour` (last 7 days) or `day` (last 90); one bucket each with `last`, `min`, `max`, `avg` |
| `GET` | `/api/boards/{boardId}/tiles/{id}/visitors` | Visitors tiles: people now and over 24 h, by referrer and country, plus the `snippet` and `lastPingAt` |

> **`PUT` on a tile is a full replace, not a patch.** Any field you omit resets to its default —
> so a request meant to rename a tile will silently clear its target, milestone and
> `expectedInterval`. To change one field: `GET` the tile, merge your change over the whole
> object, `PUT` the result back. (The MCP `update_tile` tool does this merge for you; over
> plain REST it is yours to do.)

The tile body fields and their defaults are in `references/tile-types.md`.

## Pushing readings

```sh
curl -X POST https://api.dashwall.io/api/metric/$WEBHOOK_TOKEN \
  -H 'Content-Type: application/json' \
  -d '{"value": 1240}'
```

No `Authorization` header. The response echoes back what was stored, in the shape it was sent,
plus `recordedAt`.

Rate limited to 60 requests per minute per tile. Every response carries `X-RateLimit-Limit`,
`X-RateLimit-Remaining` and `X-RateLimit-Reset`; a 429 tells you how many seconds to wait.

A visitors tile does not take this webhook: it answers 422. Its readings come from the snippet
on the customer's site, which pings `POST /api/v/{tileId}` from the browser. That route is not
an API for you to call; a ping from anywhere but a page on the tile's `site` is refused.

Raw history keeps 500 readings per tile. For a number, chart or visitors tile, the `rollups`
route above keeps hourly summaries for 90 days and daily ones for good, and week or month
comparisons fall back to them once the raw rows are gone.

## Reading the account

`GET /api/me` returns the signed-in account, including its `plan` — useful for knowing whether
you are up against the free plan's 1 board / 3 tiles before you start creating things.

## Error shapes

Two shapes, so handle both:

```json
{"message": "No tile matches this webhook token."}
```

```json
{
  "detail": "Validation failed.",
  "violations": [{"propertyPath": "targetValue", "title": "A target cannot be zero."}]
}
```

| Status | Means |
|---|---|
| 401 | Missing, invalid or revoked credential |
| 403 | Valid credential, missing scope |
| 404 | No such board, tile or webhook token |
| 422 | Validation failed, or the payload shape does not match the tile's type |
| 429 | Webhook rate limit; wait for `X-RateLimit-Reset` |

The messages are written to be actionable — read them before retrying, because most 422s are
telling you the exact field to fix.
