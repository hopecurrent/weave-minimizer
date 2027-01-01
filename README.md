# weave-minimizer

The harness that watches weaves and tightens them. Every gate writes verdicts.
Every worker produces CI outcomes. The minimizer reads both, counts cost, finds
escapes, and proposes rule changes. It is a CLI agents call, not a weave.

## The loop

```
gate judges → writes verdict memory to loom
worker builds → CI passes or fails
minimizer ledger → reads all verdicts, prints cost
minimizer escapes → finds fit verdicts where CI later failed
minimizer propose → reads escape + rules, calls one model, proposes a rule change
owner reviews → accepts or rejects
minimizer apply → writes accepted rule to loom, runs regression
```

## How rules live

Every weave loads its rules as a loom document tagged `rules:<repo>`. The
minimizer reads them with the loom adapter. The tag is the convention — no
new file format, no new API. A weave's OWN rules are a loom document like any
other memory.

## Commands

| command | what it does |
|---|---|
| `minimizer ledger` | queries loom verdict memories, prints tokens spent, tokens saved, avg cost |
| `minimizer escapes <weave>` | finds fit verdicts where CI later failed, returns escape keys |
| `minimizer propose <escape-key>` | reads escape + current rules, calls model, prints proposed rule change |
| `minimizer apply <key>` | owner approved: writes rule to loom, runs regression, prints result |

## Environment

- `CLICKHOUSE_LOOM_URL` / `CLICKHOUSE_LOOM_TOKEN` — the loom server
- `MODEL_URL` / `MODEL_KEY` / `MODEL` — the model for propose
- `WEAVE_REPO` — the repository the minimizer operates on
