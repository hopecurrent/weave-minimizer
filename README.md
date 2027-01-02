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
minimizer apply → writes accepted rule to loom, runs regression, replays the escape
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
| `minimizer ledger` | lists loom verdict memories, prints judgment and worker cost (spent, wasted, saved) |
| `minimizer escapes <weave>` | finds fit verdicts where CI later failed, returns escape keys |
| `minimizer escapes --source session` | lists the standalone session escapes directly, with no verdict join |
| `minimizer propose <escape-key>` | reads escape + current rules, calls model, prints proposed rule change |
| `minimizer apply [--accept] <proposal-id>` | owner approved: writes rule to loom and the repo, runs the weave's tests, replays the escape through the gate to confirm the improvement |
| `minimizer apply [--accept] [--no-test-gen] <proposal-id>` | owner approved: writes rule to loom and the repo, runs the weave's tests, turns the escape into a test case, prints the result |

All four subcommands are built.

### `minimizer ledger`

Reads every verdict memory in loom and prints the cost report: how many
requests the gate judged, the count in each verdict, what the gate spent
judging, what the workers spent building, and what the gate saved.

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
worker tokens spent   9000
worker tokens wasted  2000
escapes               1
tokens saved          2250
```

How it reads:

- It lists the verdict memories with `POST /v1/memory.list`, `prefix`
  `verdict/` — the prefix the `hears-verdict` leaf writes — under the wildcard
  agent, because the leaf writes them under its own. A prefix listing finds
  every verdict; a semantic search can miss some and count a partial set.
- Each entry's value is the JSON object the leaf wrote:
  `{verdict, tokens_spent, reasons}`. A value wrapped in a stol event envelope
  is also read, taking the verdict from `data.to`. `fit`, `too-big` and
  `reshape-needed` are counted by name; any other value shows as `other`.
- `tokens spent` sums the gate's own `tokens_spent`, and `avg per judgment` is
  that over the judged count.
- `worker tokens spent` sums `worker_tokens`, the field `scripts/worker-cost`
  adds to a verdict once its worker has run. `worker tokens wasted` sums it over
  the verdicts whose escape sibling `escape/<repo>/<record-id>` exists, found in
  one `POST /v1/memory.list` with `prefix` `escape/`: a change the gate passed
  that later proved wrong. `tokens saved` is the escape count times the average
  worker cost — the gate's estimated saving.

Exit codes: `0` on success, and `0` with `no verdicts found` when loom holds no
verdict memory. `1` when a required variable is missing, or loom cannot be
reached, or answers with an error.

### `minimizer propose <escape-key>`

Reads one escape and the current rules for the repo, calls the model once, and
prints the one rule change that would have caught the escape — then writes the
proposal to loom and prints its key, then the raw JSON the model returned.

```sh
minimizer propose test-escape-1234
```

```
proposal for escape/hopecurrent/weave-is-it-too-big/test-escape-1234

action  add
rule    A change request that both renames an option and adds a flag is too big: one purpose is one lane.
reason  The escape asked for a rename and a new flag at once, and the gate said fit.

proposal memory  proposal/hopecurrent/weave-is-it-too-big/1798878446-16776

raw
{"action":"add","rule":"A change request that both renames an option and adds a flag is too big: one purpose is one lane.","reason":"The escape asked for a rename and a new flag at once, and the gate said fit.","escape":"escape/hopecurrent/weave-is-it-too-big/test-escape-1234"}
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
- **The proposal memory.** After printing, it writes the proposal to loom under
  the key `proposal/<repo>/<id>`, where `<id>` is fresh for each run. The value
  is the model's `{action, rule, reason}` plus the `escape` key it answers, so an
  owner can trace it. The key is printed as `proposal memory  …`, and `apply`
  takes the trailing id. A write that fails exits `1`, because without the memory
  `apply` has nothing to read.

Exit codes: `0` on success. `1` when a required variable is missing, or the
escape memory does not exist, or loom is unreachable, or the model is
unreachable, or answers an error, or answers content that is not JSON, or the
proposal memory cannot be written.

### `minimizer apply [--accept] [--no-test-gen] <proposal-id>`

Writes an accepted proposal's rule to loom and to the weave's own rules file,
then runs the weave's tests, then turns the escape the proposal answers into a
permanent test case and prints the result. This is the one subcommand that
changes anything, so the person's word is the gate: it prints the proposal for
review and reads `yes` from stdin, or `--accept` takes the word as given.
`--no-test-gen` skips the test-case step.

```sh
minimizer apply --accept 1798878446-16776
```

```
proposal proposal/hopecurrent/weave-is-it-too-big/1798878446-16776

action  add
rule    A change request that both renames an option and adds a flag is too big: one purpose is one lane.
reason  The escape asked for a rename and a new flag at once, and the gate said fit.

wrote the rule to loom at rules/hopecurrent/weave-is-it-too-big/rules.md (tag rules:hopecurrent/weave-is-it-too-big)
wrote the rule to D:/hopecurrent/weave-is-it-too-big/guidelines/rules.md

running the weave tests: stol test cases/*.json (in D:/hopecurrent/weave-is-it-too-big)

tests passed

replaying the escape through the gate: escape/hopecurrent/weave-is-it-too-big/test-escape-1234
improvement confirmed: the gate now refuses what it used to pass.
test case  D:/hopecurrent/weave-is-it-too-big/cases/escape-1.json

confirming the new case: stol test cases/*.json (in D:/hopecurrent/weave-is-it-too-big)

the new case passed
committed the test case to D:/hopecurrent/weave-is-it-too-big
```

How it reads:

- **The proposal.** It reads the memory whose key is
  `proposal/<repo>/<proposal-id>`, where `<repo>` is `WEAVE_REPO`. `memory.get`
  runs under the wildcard agent, because `propose` writes it under its own. The
  rule it applies is the value's `rule`; the escape it replays is the value's
  `escape`.
- **The current rules.** It searches the documents tagged `rules:<repo>` and
  reads each whole, the same read `propose` makes, so the new rule joins the
  rules already there rather than replacing them.
- **The write to loom.** It adds the rule to the first rules document the search
  returned, with `knowledge.add` under the same tag, so the weave's next run
  loads it. With no rules document yet, it starts one.
- **The write to the repo.** It appends the rule to `WEAVE_RULES_FILE` (default
  `guidelines/rules.md`) under `WEAVE_DIR`, so the rule lives in the repo too,
  not only in loom.
- **The tests.** It runs `WEAVE_TEST` (default `stol test cases/*.json`) in
  `WEAVE_DIR` and prints what it returns. A failure warns and still goes on:
  the rule is committed by then, and reverting it is the owner's move.
- **The replay.** It reads the escape the proposal answers, takes the request
  from it, and runs that request through the gate again, now that the new rule
  is in place. The gate is a weave hosted by stol: the minimizer starts
  `stol --host "$WEAVE_HOST_FILE"` on a free port with a data file of its own,
  posts the request as a record, polls `GET /records/<id>` until the record
  leaves its running states and rests, and reads the verdict. A verdict of
  `too-big` or `reshape-needed` means the gate now refuses what it used to pass,
  and the improvement is confirmed; a verdict of `fit` means it still passes the
  request, and the improvement is NOT confirmed.
- **The test case.** Unless `--no-test-gen`, it then turns the escape this
  proposal answers into a permanent test case. It reads the escape memory the
  proposal names, takes the request text and the record id from it, and writes
  `<WEAVE_DIR>/cases/escape-<record-id>.json` as
  `{id, request, expect, via, from}` — the case's name, the request, the verdict
  the gate must now give, `via: minimizer-apply`, and the escape key it came from.
  The expected verdict is the escape's own `new_verdict` (what a replay recorded
  after the rule was applied), or `not-fit` when the escape carries none, because
  an escape is a fit verdict that no longer fits. It prints the path as
  `test case  …`, then runs the weave's tests again to confirm the new case
  passes. When they pass, it commits the case to the weave's repository with
  `git`; when they do not, or the weave is not a git checkout, it prints the
  `git add … && git commit …` to run by hand. A case that is not valid JSON is
  never committed. The case is the minimizer's own shape, not a weave's: a weave
  reads its cases with `stol test`, whose stricter schema a minimizer case does
  not satisfy, so the case is a record of the escape that an operator runs, not
  a case `stol` itself reads.

Exit codes: `0` on success, and `0` when the weave's tests fail, because the
rule is committed and the failure is a warning, and the replay is what decides
the outcome. `1` when a required variable is missing, the proposal or escape
memory does not exist, loom is unreachable, the owner does not confirm, the
gate still passes the request, or the gate cannot be run.

### `minimizer apply` — the replay

The replay is the point of the whole loop: the rule was proposed because the
gate passed a request that later proved wrong, so applying the rule has to be
checked against that same request. The escape key comes from the proposal
memory, and the request from the escape's own value.

```
replaying the escape through the gate: escape/hopecurrent/weave-is-it-too-big/test-escape-1234
improvement confirmed: the gate now refuses what it used to pass.
```

- When the gate now says `too-big` or `reshape-needed`, apply prints
  `improvement confirmed` and exits `0`.
- When the gate still says `fit`, apply prints
  `improvement NOT confirmed: the gate still passes this request. The rule
  change did not catch the escape.` and exits `1`.
- When the gate cannot start, refuses the record, or never rests inside the poll
  budget, apply prints the error and exits `1`.

The gate makes real model calls, so the replay needs `MODEL_URL`, `MODEL_KEY`
and `MODEL` in the environment. It needs `WEAVE_DIR` with the updated rules
(both `WEAVE_RULES_FILE` and the rules document the gate loads) and a `stol`
binary on `PATH`. `WEAVE_HOST_FILE` names the gate's threading, the file
`stol --host` serves; by default the replay takes the one `*.json` beside the
weave's document in `WEAVE_DIR`.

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
  `ledger`, `escapes`, `propose`, `apply`, and `scripts/escape-writer`.
- `MODEL_URL` / `MODEL_KEY` / `MODEL` — the model for `propose`, and the model
  the gate reaches during `apply`'s replay. Required by `propose` and by
  `apply`; not used by the other two.
- `WEAVE_REPO` — the repository the minimizer operates on. Required by `propose`
  and `apply`, because the escape, rules and proposal keys are built from it.
- `WEAVE_DIR` — the weave's checkout on disk, where its own rules file lives.
  Used by `apply`; it defaults beside the script, under the repository's own
  name.
- `WEAVE_RULES_FILE` — the local rules file under `WEAVE_DIR`. Used by `apply`;
  it defaults to `guidelines/rules.md`.
- `WEAVE_TEST` — the weave's test command. Used by `apply`; it defaults to
  `stol test cases/*.json`, run in `WEAVE_DIR`.
- `WEAVE_HOST_FILE` — the gate's threading, the JSON `stol --host` serves during
  `apply`'s replay. Used by `apply`; it defaults to the one `*.json` beside the
  weave's document in `WEAVE_DIR`.
  `stol test cases/*.json`, run in `WEAVE_DIR`. It is run twice: once as the
  rule's regression, and once to confirm the generated test case passes.

A `.env` beside the script is sourced first, if present. `.env` is gitignored;
copy `.env.example` to start one.

## Test

`test/ledger-test` writes three known verdict memories to loom, runs
`minimizer ledger`, and checks the report's counts against them. Each verdict
carries a `worker_tokens` cost, and one has an escape sibling, so the worker
lines (spent, wasted, saved) are measured too. The namespace is shared, so it
measures the delta its writes make over a baseline it reads first, then deletes
what it wrote. Loom merges a value it has seen (and near-duplicates), so each
verdict's value is made unique.

It needs a real loom, with a token that can write and read `engineering`:

```sh
export CLICKHOUSE_LOOM_URL=http://localhost:7777
export CLICKHOUSE_LOOM_TOKEN=…
./test/ledger-test
```

`test/propose-test` writes one escape memory and one rules document to loom,
starts a mock model that answers a fenced JSON proposal, runs
`minimizer propose`, and checks the output shape, the proposal memory it wrote,
and the exit codes. It works against a test repo tag of its own and deletes
everything it wrote. It needs the same loom, and `python3` for the mock:

```sh
export CLICKHOUSE_LOOM_URL=http://localhost:7777
export CLICKHOUSE_LOOM_TOKEN=…
./test/propose-test
```

`test/escape-writer-test` feeds one known escape event to
`scripts/escape-writer`, reads the memory back with `memory.get` to check the
key and the value, then writes the fit verdict for the same record and runs
`minimizer escapes` to show the escape is found end to end. It works under a
repository name of its own and deletes everything it wrote.

`test/apply-test` writes one proposal, one escape and one rules document to
loom, lays out a small weave checkout with a `guidelines/rules.md` and a mock
test command, runs `minimizer apply --accept`, and checks that the rule landed
in loom and in the file, that the test ran, that a failing test warns but still
exits `0`, and that a decline or a missing proposal exits `1`. A mock `stol` on
`PATH` answers a fixed verdict, so no real model is reached. It works against a
test repo tag of its own and deletes everything it wrote. Both tests need the
same loom:
`test/apply-test` writes one proposal memory, one escape memory and one rules
document to loom, lays out a small weave checkout with a `guidelines/rules.md`
and a mock test command, runs `minimizer apply --accept`, and checks that the
rule landed in loom and in the file, that the test ran, that a failing test warns
but still exits `0`, that a decline or a missing proposal exits `1`, that a test
case file is generated from the escape and is valid JSON with the escape's
request and new verdict, and that `--no-test-gen` skips it. It works against
a test repo tag of its own and deletes everything it wrote. Both tests need the same
loom:

```sh
export CLICKHOUSE_LOOM_URL=http://localhost:7777
export CLICKHOUSE_LOOM_TOKEN=…
./test/escape-writer-test

or

./test/apply-test
```

`test/apply-replay-test` writes one verdict, one escape and one proposal to
loom, lays out a small weave checkout with a rules file and a gate host file,
and runs `minimizer apply --accept`. A mock `stol` on `PATH` answers a fixed
verdict, so it drives the replay to each outcome: `too-big` and
`reshape-needed` confirm the improvement and exit `0`, `fit` denies it and exits
`1`, and a gate that never rests times the replay out and exits `1`. It also
checks that the record the gate judged is the escape's request, and that a
proposal with no escape key exits `1`. It works against a test repo tag of its
own and deletes everything it wrote. It needs the same loom and `python3` for
the mock gate:

```sh
export CLICKHOUSE_LOOM_URL=http://localhost:7777
export CLICKHOUSE_LOOM_TOKEN=…
./test/apply-replay-test
```

Requires `bash`, `curl`, `jq` and, for the mock model and the mock gate,
`python3`.