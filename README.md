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

Only `ledger` and `propose` are built today. `escapes` and `apply` are the shape
they will take.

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

### `minimizer propose <escape-key>`

Reads one escape and the current rules for the repo, calls the model once, and
prints the one rule change that would have caught the escape — then the raw JSON
the model returned.

```sh
minimizer propose test-escape-1234
```

```
proposal for escape/hopecurrent/weave-is-it-too-big/test-escape-1234

action  add
rule    A change request that both renames an option and adds a flag is too big: one purpose is one lane.
reason  The escape asked for a rename and a new flag at once, and the gate said fit.

raw
{"action":"add","rule":"A change request that both renames an option and adds a flag is too big: one purpose is one lane.","reason":"The escape asked for a rename and a new flag at once, and the gate said fit."}
```

How it reads:

- **The escape.** It reads the memory whose key is `escape/<repo>/<escape-key>`,
  where `<repo>` is `WEAVE_REPO`. `memory.get` runs under the wildcard agent,
  because the escapes subcommand writes it under its own. It needs the value to
  carry the request, the files and what the gate said; any names those fields
  use are read where they can be, and the whole value is passed on either way.
- **The rules.** It searches the knowledge documents tagged `rules:<repo>`,
  then reads each whole with `knowledge.get` — search returns passages, and the
  model needs the rules as they stand, not a sample of them.
- **The model.** One request to `MODEL_URL` + `/v1/chat/completions`, with the
  system message that fixes the answer as
  `{action: 'add'|'change', rule, reason}` and a user message carrying the escape
  and the rules. The reply may be a bare JSON object or a fenced one; anything
  else is printed raw and refused. No `temperature` drift: the call pins
  `temperature: 0`, the discipline the gates themselves use.

Exit codes: `0` on success. `1` when a required variable is missing, or the
escape memory does not exist, or loom is unreachable, or the model is
unreachable, or answers an error, or answers content that is not JSON.

## `escape-writer`

`minimizer escapes` finds escapes that are already in loom. `escape-writer`,
at `scripts/escape-writer`, is the other half: the script a CI job calls when a
build fails for a record the gate judged fit. It writes the escape memory the
`escapes` subcommand reads.

It takes one JSON event on stdin:

```json
{
  "repo": "hopecurrent/weave-is-it-too-big",
  "record_id": "the gate record id that was judged fit",
  "request": "the original request text",
  "files": ["the files the change touched"],
  "tokens_spent": 123,
  "ci_failure": { "url": "…", "test": "…", "error": "…" },
  "source": "ci"
}
```

- `repo` and `record_id` are required; together they build the memory key
  `escape/<repo>/<record-id>`, the exact key `minimizer escapes` looks for.
- `source` defaults to `ci` when the event omits it.
- The whole event is stored unchanged as the memory's value (a JSON string), and
  its `files` array is stored on the memory's `files` field.
- It writes as agent `design-loop`, org `hopecurrent`, namespace `engineering`.

```sh
echo "$event" | escape-writer
```

A memory loom reports as already existing (a `conflict_verdict` of `existing`)
is reported as a warning and left as it stands. Exit codes: `0` on success, on a
memory that already exists, and `1` when a required variable is missing, or loom
cannot be reached, or answers non-2xx.

## Environment

- `CLICKHOUSE_LOOM_URL` / `CLICKHOUSE_LOOM_TOKEN` — the loom server. Required by
  `ledger`, `escapes`, `propose` and `scripts/escape-writer`.
- `MODEL_URL` / `MODEL_KEY` / `MODEL` — the model for `propose`. Required by
  `propose`; not used by `ledger`.
- `WEAVE_REPO` — the repository the minimizer operates on. Required by `propose`,
  because the escape key and the rules tag are built from it.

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

`test/propose-test` writes one escape memory and one rules document to loom,
starts a mock model that answers a fenced JSON proposal, runs
`minimizer propose`, and checks the output shape and the exit codes. It works
against a test repo tag of its own and deletes everything it wrote. It needs the
same loom, and `python3` for the mock:

```sh
export CLICKHOUSE_LOOM_URL=http://localhost:7777
export CLICKHOUSE_LOOM_TOKEN=…
./test/propose-test
```

`test/escape-writer-test` feeds one known escape event to
`scripts/escape-writer`, reads the memory back with `memory.get` to check the
key and the value, then writes the fit verdict for the same record and runs
`minimizer escapes` to show the escape is found end to end. It works under a
repository name of its own and deletes everything it wrote. It needs the same
loom:

```sh
export CLICKHOUSE_LOOM_URL=http://localhost:7777
export CLICKHOUSE_LOOM_TOKEN=…
./test/escape-writer-test
```

Requires `bash`, `curl`, `jq` and, for `propose-test`, `python3`.
