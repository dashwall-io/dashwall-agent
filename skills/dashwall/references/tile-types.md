# Tile types

A tile's `type` decides two things: how the wall renders it, and which payload shape its
webhook accepts. Pushing the wrong shape returns 422 with a message naming the right one.

`type` defaults to `number`.

| Type | Shows | Fed with |
|---|---|---|
| `number` | One big figure, with optional target, delta and sparkline | `{"value": 42}` |
| `chart` | The same history as bars or a line, with a scale | `{"value": 42}` |
| `leaderboard` | Ranked rows, ordered by `targetDirection` | `{"rows": [{"label": "Alice", "value": 120}]}` |
| `status` | A red / amber / green state with a short message | `{"status": "ok", "label": "All systems go"}` |

Note that `number` and `chart` are fed identically — they are two renderings of the same
series. Switching a tile between them with `update_tile` keeps its history and its webhook
token, so it is a safe thing to change your mind about.

## Which fields apply to which type

Setting a field on a type that ignores it is not an error, but it will not do anything.

| Field | Applies to | Default |
|---|---|---|
| `unit` | number, chart, leaderboard rows | — (max 16 chars) |
| `decimals` | number, chart, leaderboard rows | `0` (0–4) |
| `showSparkline` | number only | `false` |
| `chartStyle` | chart only | `"bar"` |
| `chartPoints` | chart only | `12` (4–30) |
| `leaderboardRows` | leaderboard only | `5` (3–10) |
| `targetValue` | number, chart | — (cannot be `0`) |
| `targetDirection` | number, chart, **and leaderboard ranking** | `"higher_is_better"` |
| `comparisonPeriod` | number, chart | — |
| `milestoneValue` + `milestoneType` | number, chart | — (both or neither) |
| `expectedInterval` | all types | — (60–604800 seconds) |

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

## Targets, comparisons and milestones

- **`targetValue` + `targetDirection`** render a progress bar and a `72% of target` label.
- **`comparisonPeriod`** (`hour`, `day`, `week`, `month`) renders `+12.4% vs last week`, with
  the arrow coloured by `targetDirection` — so a drop shows green when lower is better. The
  delta stays hidden until the tile has been fed for a full period; that is expected, not a bug.
- **`milestoneValue` + `milestoneType`** (`confetti`, `flash`, `pulse`) fire a celebration when
  the threshold is crossed. Both fields are required together.

Set `targetDirection` even when there is no target: it is what tells the wall whether a rise
is good news.
