# Tile types

A tile's `type` decides two things: how the wall renders it, and how it is fed. Four types
take a webhook payload, and pushing the wrong shape returns 422 with a message naming the right
one. The fifth, `visitors`, is fed by a snippet on a website and refuses every push.

`type` defaults to `number`.

| Type | Shows | Fed with |
|---|---|---|
| `number` | One big figure, with optional target, delta and sparkline | `{"value": 42}` |
| `chart` | The same history as bars or a line, with a scale | `{"value": 42}` |
| `leaderboard` | Ranked rows, ordered by `targetDirection` | `{"rows": [{"label": "Alice", "value": 120}]}` |
| `status` | A red / amber / green state with a short message | `{"status": "ok", "label": "All systems go"}` |
| `visitors` | People on a website right now, with optional target, delta and sparkline | A one-line snippet on that site, not the webhook |

Note that `number` and `chart` are fed identically — they are two renderings of the same
series. Switching a tile between them with `update_tile` keeps its history and its webhook
token, so it is a safe thing to change your mind about.

## Which fields apply to which type

Setting a field on a type that ignores it is not an error, but it will not do anything.

| Field | Applies to | Default |
|---|---|---|
| `unit` | number, chart, leaderboard rows | — (max 16 chars) |
| `decimals` | number, chart, leaderboard rows | `0` (0–4) |
| `showSparkline` | number, visitors | `false` |
| `chartStyle` | chart only | `"bar"` |
| `chartPoints` | chart only | `12` (4–30) |
| `leaderboardRows` | leaderboard only | `5` (3–10) |
| `targetValue` | number, chart, visitors | — (cannot be `0`) |
| `targetDirection` | number, chart, visitors, **and leaderboard ranking** | `"higher_is_better"` |
| `comparisonPeriod` | number, chart, visitors | — |
| `milestoneValue` + `milestoneType` | number, chart, visitors | — (both or neither) |
| `expectedInterval` | every type except visitors | — (60–604800 seconds) |
| `site` | visitors only, and required there | — (a hostname, e.g. `example.com`) |

## number

The default, and usually the right one. One figure, as large as the tile allows.

A currency `unit` renders in front of the number (`€1,240`), anything else after it (`42%`).
`showSparkline` adds a small trend line under the figure — enough to see a direction, not
enough to read values off. If you want people to actually read the shape, use a `chart`.

## chart

Same data, plotted. `chartPoints` is how many of the most recent readings to draw.

`chartStyle: "bar"` starts the axis at zero, so bar heights compare honestly — use it for
counts and volumes. `chartStyle: "line"` follows the data's own range, which is the only way
to see movement in a number that hovers (conversion rate, uptime, latency).

## leaderboard

Fed the whole ranking each time, not one row at a time:

```json
{"rows": [{"label": "Alice", "value": 120}, {"label": "Bob", "value": 96}]}
```

The API ranks the rows for you using `targetDirection` — `lower_is_better` puts the *smallest*
value on top, which is what you want for something like time-to-first-response. Push more rows
than `leaderboardRows` and the extras are simply not displayed, so it is fine to send the full
list and let the wall cut it.

## status

A single state with an optional one-line label:

```json
{"status": "ok", "label": "All systems go"}
```

Valid states are `ok`, `warning`, `error` and `unknown`. Use `unknown` — it renders grey rather
than falsely green — when the thing that reports this is itself not reporting. That is more
honest than guessing, and on a wall in a corridor the difference matters.

A status tile with an `expectedInterval` falls back to "No data" once it goes stale, rather
than showing a green light nobody has confirmed since Tuesday.

## visitors

The number of people on a website right now: distinct visitors seen in the last five minutes.
It takes a `site`, the hostname it counts (a full URL is accepted and reduced to the host;
subdomains count too), and it is fed by one line pasted before `</body>` on that site:

```html
<script async src="https://api.dashwall.io/v.js" data-tile="TILE_ID"></script>
```

`data-tile` is the tile's `id`, not its `webhookToken`: the id is safe to put in page source,
the token is not. Over MCP, `get_visitor_breakdown` returns the exact line; over REST it is
`GET /api/boards/{boardId}/tiles/{id}/visitors`. You cannot install it yourself, so hand the
line to your human and say which site it goes on.

What to expect:

- **Dashwall records the count itself, every 30 seconds.** `push_metric` on a visitors tile is
  refused with a 422, and `expectedInterval` is fixed at two minutes, so if recording ever stops
  the tile goes stale on its own.
- **Until the snippet reports, the tile is waiting** (`recordedAt: null`, and `lastPingAt: null`
  in the breakdown). That means "not installed yet", not "nobody came".
- **Pings from any other site are refused.** The page's origin must be `site` or a subdomain.
- **No cookies, nothing stored in the browser.** Visitors are counted by a hash that rotates
  daily; the IP is never kept. Ad blockers and bot filtering mean the count is a good
  indication, not an audit figure, so do not present it as one.
- **The breakdown is owner-only.** Referrers and countries are in the visitors endpoint, never
  on the public wall or in `state`.

Give it a `comparisonPeriod` of `day` or `week` to show how today compares; that works once
the tile has been counting for a full period.

## Targets, comparisons and milestones

- **`targetValue` + `targetDirection`** render a progress bar and a `72% of target` label.
- **`comparisonPeriod`** (`hour`, `day`, `week`, `month`) renders `+12.4% vs last week`, with
  the arrow coloured by `targetDirection` — so a drop shows green when lower is better. The
  delta stays hidden until the tile has been fed for a full period; that is expected, not a bug.
- **`milestoneValue` + `milestoneType`** (`confetti`, `flash`, `pulse`) fire a celebration when
  the threshold is crossed. Both fields are required together.

Set `targetDirection` even when there is no target: it is what tells the wall whether a rise
is good news.
