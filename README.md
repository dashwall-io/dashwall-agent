# Dashwall agent skill

The agent skill for [Dashwall](https://www.dashwall.io) — a live KPI wall for an office screen.
It teaches an AI assistant how to build a board, feed it, and check what the display is actually
showing.

A skill is not a program. It is instructions your agent reads when the task calls for it, plus
reference material it loads only when it needs it. Nothing here runs on its own.

## Install

**Any agent that reads skills** — Claude Code, Cursor, Codex, Windsurf:

```sh
npx skills add dashwall-io/dashwall-agent
```

**Claude Code, as a plugin:**

```
/plugin marketplace add dashwall-io/dashwall-agent
/plugin install dashwall@dashwall
```

**By hand** — clone this repo and copy `skills/dashwall/` into your project's `.claude/skills/`
(or `~/.claude/skills/` to have it everywhere).

## Setup

Your agent needs a way to reach your account. Two options, and the skill handles both:

- **The Dashwall MCP server** — hosted at `https://mcp.dashwall.io/mcp`, speaks OAuth, so the
  client asks you to approve it on a Dashwall consent screen and nothing is pasted anywhere.
  Install with `claude mcp add --transport http dashwall https://mcp.dashwall.io/mcp`, or see
  [dashwall-mcp](https://www.npmjs.com/package/dashwall-mcp) for Cursor and Codex.
- **An API key** — create one on the Agents page of your dashboard. It can be read-only, and it
  can expire. Set it as `DASHWALL_API_KEY`.

With the MCP server connected the skill uses its tools. Without it, the skill drives the REST
API directly, which is why it is still useful to an assistant that speaks no MCP at all.

## What is in here

```
skills/dashwall/
├── SKILL.md                    # when to reach for Dashwall, and how to build a wall well
└── references/
    ├── rest-api.md             # endpoints, auth, scopes, error shapes
    └── tile-types.md           # the four tile types and which fields apply to each
```

Only the description at the top of `SKILL.md` sits in your agent's context permanently. The body
loads when the skill becomes relevant, and the references only when they are reached for — so
the detail costs nothing to have installed.

## What it knows that the API docs do not

- `PUT` on a tile is a full replace, so a request meant to rename one silently clears its target,
  milestone and staleness interval.
- Scopes are enforced by HTTP method, not per endpoint: every `GET` needs `boards:read`,
  everything else needs `boards:write`.
- A tile with `recordedAt: null` has never been fed — that is *waiting*. A tile with
  `stale: true` was fed once and then went quiet — that is a **dead feed**, and pushing another
  value hides the problem instead of fixing it.

## Links

- [Dashwall](https://www.dashwall.io) · [for agents](https://www.dashwall.io/agents)
- [`dashwall-mcp`](https://www.npmjs.com/package/dashwall-mcp) — the MCP server, stdio and hosted
- Questions: hello@dashwall.io

## License

MIT
