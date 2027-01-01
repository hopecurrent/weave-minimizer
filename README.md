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

## Install

`minimizer` is the one script at the repository root. Put it on your `PATH`:

```sh
install -m 0755 minimizer ~/.local/bin/minimizer
```

## Commands

| command | what it does |
|---|---|
| `minimizer ledger` | queries loom verdict memories, prints tokens spent, tokens saved, avg cost |
| `minimizer escapes <weave>` | finds fit verdicts where CI later failed, returns escape keys |
| `minimizer propose <escape-key>` | reads escape + current rules, calls model, prints proposed rule change |
| `minimizer apply <key>` | owner approved: writes rule to loom, runs regression, prints result |

Only `ledger` is built today. The rest are the shape they will take.

### `minimizer ledger`

Reads every verdict memory in loom and prints the cost report: how many
requests the gate judged, the count in each verdict, the tokens spent, and the
average cost of one judgment.

```sh
minimizer ledger
```

```
verdict ledger — hopecurrent/engineering

judged            4
fit               2
too-big           1
reshape-needed    1
tokens spent      600
avg per judgment  150
```

How it reads:

- It queries loom with `POST /v1/memory.search`, body `{org, namespace, query}`,
  with `org` `hopecurrent`, `namespace` `engineering` and `query` `verdict`, and
  keeps the hits whose `memory_key` starts `verdict/` — the prefix the
  `hears-verdict` leaf writes.
- It then reads those memories' values in one `POST /v1/memory.bulk_get`, under
  the wildcard agent, because the leaf writes them under its own agent. The
  value is the JSON object the leaf wrote: `{verdict, tokens_spent, reasons}`.
  A value wrapped in a stol event envelope is also read, taking the verdict from
  `data.to`.
- `fit`, `too-big` and `reshape-needed` are counted by name; any other value
  shows as `other`.

Exit codes: `0` on success, and `0` with `no verdicts found` when loom holds no
verdict memory. `1` when a required variable is missing, or loom cannot be
reached, or answers with an error.

## Environment

- `CLICKHOUSE_LOOM_URL` / `CLICKHOUSE_LOOM_TOKEN` — the loom server. Required by
  `ledger`.
- `MODEL_URL` / `MODEL_KEY` / `MODEL` — the model for `propose`. Read from the
  environment; not used by `ledger`.
- `WEAVE_REPO` — the repository the minimizer operates on.

A `.env` beside the script is sourced first, if present. `.env` is gitignored;
copy `.env.example` to start one.

## Test

`test/ledger-test` writes three known verdict memories to loom, runs
`minimizer ledger`, and checks the report's counts against them. The namespace
is shared, so it measures the delta its three writes make over a baseline it
reads first, then deletes what it wrote.

It needs a real loom, with a token that can write and read `engineering`:

```sh
export CLICKHOUSE_LOOM_URL=http://localhost:7777
export CLICKHOUSE_LOOM_TOKEN=…
./test/ledger-test
```

Requires `bash`, `curl` and `jq`.
