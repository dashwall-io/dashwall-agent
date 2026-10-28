---
name: dashwall
description: Build, feed and verify a Dashwall KPI wall — create boards and tiles, push readings through tile webhooks, put live website visitors on the wall with a snippet, and read back what the display is actually showing. Use when the user mentions Dashwall, a metrics wall, a KPI screen, an office TV dashboard, or wants live numbers up on a display.
last-updated: 2026-10-29
---

# Dashwall

> **This skill goes stale the way a tile does.** It was accurate on the `last-updated` date
> above. Once that is more than 90 days ago, do what the wall does with an ageing reading: keep
> using it, but say how old it is — mention the date before leaning on the exact payload shapes
> below.
>
> Refresh with `npx skills update`, or `/plugin marketplace update` if it arrived as a Claude
> Code plugin. Source:
> [github.com/dashwall-io/dashwall-agent](https://github.com/dashwall-io/dashwall-agent).

A Dashwall board is a full-screen wall of tiles, meant to be read from across an office. Each
tile owns a `webhookToken`; POST a reading to that token and every connected screen animates to
the new value in under a second.

The wall is a display, not an app. There is no navigation on it and nothing to click — so
everything you build has to make sense at a glance, from four metres away.

## Pick a route first

**If the Dashwall MCP tools are available** — `create_board`, `add_tile`, `get_board_state`
and friends — use them. Auth is already handled, `update_tile` merges partial changes for you,
and errors come back as readable sentences.

**Otherwise** use the REST API directly with `curl`. You need a `dw_` API key from the Agents
page of the dashboard. See `references/rest-api.md` for endpoints, auth and the payload shapes.

Both routes reach the same API, so the rest of this document applies either way.

## Where the credential lives

It depends on the route, and one route needs no credential at all:

| Route | Where the credential sits |
|---|---|
| Hosted MCP server | Nowhere you can see. The client runs OAuth and keeps the token itself. |
| Local MCP server | Set once in the MCP client's own config: `claude mcp add dashwall -e DASHWALL_API_KEY=dw_… -- npx -y dashwall-mcp` |
| REST fallback | `DASHWALL_API_KEY` in the shell environment — that is the only place `curl` picks it up on its own. |
| Pushing readings only | **Nothing.** The tile's `webhookToken` is the whole authentication, and `add_tile` and `get_board` hand it to you. |

That last row is worth reading twice: an agent whose only job is feeding an existing wall never
needs a credential at all. Ask for one only when you have to create or change something.

For the REST fallback, the user exports `DASHWALL_API_KEY` in their shell profile, or keeps it
in the project's `.env` — and if it goes in `.env`, that file must be gitignored before the key
is written to it.

**If there is no key, ask for one. Do not go looking for it.** Creating a key needs a dashboard
session, so it is not something you can do on the user's behalf: point them at the Agents page
of the dashboard and stop there. Never hunt through `.env` files, shell profiles, keychains or
other projects for a credential that might work, and never write the key into a file you create,
a command you echo back, or a commit.

## The one thing people get wrong

`webhookToken` is returned when a tile is **created**, and it is what you need to feed it.
Store it the moment you get it. If you lose it, you have to read it back with `get_board`
(or `GET /api/boards/{id}`) — it is deliberately absent from the read-side `state` payload.

## Building a wall

1. **Create the board.** Keep the returned `displayUrl` — that is the link that goes on the TV.
   It is public and needs no login, which is the point: a screen in a hallway cannot log in.
2. **Add tiles one at a time**, in the order they should appear. Choose the `type` deliberately;
   see `references/tile-types.md`. The type decides which payload shape the tile accepts, and
   the wrong shape is refused.
3. **Give numbers meaning.** A bare figure carries no judgement. Set `targetValue` +
   `targetDirection` on anything with a goal, and `comparisonPeriod` on anything whose trend
   matters — that turns `1240` into `1240, 72% of target, +12.4% vs last week`.
4. **Set `expectedInterval` on anything fed on a schedule.** Without it a tile can never go
   stale, so a broken feed looks exactly like a quiet one. This is the single most valuable
   field for an unattended agent, because it is how you notice your own feed has died.
5. **Push a first reading to every tile.** A tile that has never been fed renders as *waiting*,
   which looks like a bug to whoever walks past.

## Feeding it

The webhook authenticates with the tile token alone — no API key, no scope, no header beyond
the content type:

```sh
curl -X POST https://api.dashwall.io/api/metric/$WEBHOOK_TOKEN \
  -H 'Content-Type: application/json' \
  -d '{"value": 1240}'
```

Send the shape the tile's type accepts — `{"value": …}` for number and chart tiles,
`{"rows": […]}` for leaderboards, `{"status": …}` for status tiles. Sending the wrong one gets
a 422 naming the shape that tile does accept.

A `visitors` tile is the exception: it takes no pushes at all. It counts the people on a
website from a one-line snippet on that site, which you hand to your human to paste. See
`references/tile-types.md` for the line and what to expect while it is not installed yet.

## Verify before you say it works

Do not report a wall as done until you have read it back with `get_board_state` (or
`GET /api/boards/{id}/state`). It returns exactly what the display renders right now: latest
value, `stale`, `deltaPercent`, target state and the plotted history.

Read the result properly, because two states look similar and mean opposite things:

- `recordedAt: null` — the tile has **never** been fed. Waiting, not broken. Push a value.
- `stale: true` — a reading arrived once, but not recently enough for its `expectedInterval`.
  The wall has dimmed it. Something upstream stopped; fix the feed, do not just push again.

## Limits that will bite you

| Limit | Value |
|---|---|
| Boards | Free: 1. Pro: 10 |
| Tiles per board | Free: 3. Pro: 12 |
| Webhook rate | 60 requests per minute, per tile |
| Stored history | 500 readings per tile; hourly summaries for 90 days and daily ones for good on number, chart and visitors tiles |

Tile types, targets and comparisons are **not** plan-gated — only the counts differ, so never
tell a user that a chart or a leaderboard needs an upgrade.

A rate-limited push returns 429 with `X-RateLimit-Reset`. If you are feeding faster than once
per second, batch instead: the wall cannot be read that fast anyway.

## Things that will be refused

- A milestone needs **both** `milestoneValue` and `milestoneType` — one without the other fails
  validation.
- `targetValue` cannot be `0`. Use a target the number can be a percentage of.
- Managing API keys needs a real dashboard session. A `dw_` key cannot mint another key, by
  design, so never try to bootstrap credentials from an agent.
- A write with a read-only credential is refused with a message naming the missing scope
  (`boards:write`). Nothing partial happens.

## Choosing well

The difference between a wall people look at and one they stop noticing is mostly restraint:

- **Fewer, bigger tiles.** Three numbers everyone knows beat twelve nobody reads.
- **Set `targetDirection` even without a target.** It decides whether a rise is coloured green
  or red — so response time, backlog and churn need `lower_is_better`, or the wall celebrates
  the wrong direction.
- **Bars start at zero, lines follow the data.** Use a `chart` with `bar` to compare sizes
  honestly, `line` to show the shape of a number that barely moves.
- **Save milestones for things worth interrupting a room for.** Confetti on every deploy stops
  meaning anything by Wednesday.
