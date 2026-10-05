# devin-metrics

Local-only session observability: sessions per day/week, per-project and per-model rollups, context-size peaks, longest sessions, tool-call mix. JSON + markdown output, zero telemetry.

## Why it exists

You cannot improve what you don't measure — and Devin usage data is all local. Metrics turns it into trends: where context blows up, which projects eat sessions, which models get used.

## Install

```bash
pipx install devin-metrics
```

Requires Python 3.10+ unless noted. Linux, Personal Windows and Corporate Windows are supported; see the repo's platform READMEs for differences.

## Core commands

| Command | What it does |
|---|---|
| `devin-metrics report` | the main rollup report |
| `devin-dashboard` | companion dashboard entry point |

## What it touches

**Reads:** `sessions.db` and related stores.
**Writes:** report output only.

## Limitations

- Local data does **not** reliably persist cost: `cost_usd` renders as `-` (unknown), never as zero.
- No telemetry leaves the machine — by design, not by flag.

---
*Unofficial community project. Not affiliated with Cognition AI. Part of the [devin-* ecosystem](https://github.com/Icaro0310/awesome-devin).*
