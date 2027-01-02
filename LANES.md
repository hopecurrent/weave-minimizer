# Lanes

| id | where | what | state | waits on |
|---|---|---|---|---|
| M1 | minimizer | README, LANES, .env.example | open | — |
| M2 | minimizer | `minimizer` CLI skeleton: subcommand dispatch, usage, env checks | done | M1 |
| W1 | weave | cost ledger: leaves write `tokens_spent` on the record | open | — |
| W2 | weave | verdict adapter: `hears-verdict` writes to loom instead of log file | open | — |
| W3 | weave | rule loading: `too-big.tsv` loaded as loom document `rules:weave-is-it-too-big` | open | — |
| M3 | minimizer | `minimizer ledger`: queries loom verdicts, prints cost report | done | W2 |
| M4 | minimizer | `minimizer escapes`: finds fit verdicts where CI later failed | open | W2 |
| M5 | minimizer | `minimizer propose`: reads escape + rules, calls model, prints proposed rule | done | M4, W3 |
| M6 | minimizer | `minimizer apply`: writes accepted rule to loom, runs regression | done | M5 |
| M7 | minimizer | `minimizer apply`: replays the escape through the gate, confirms or denies the improvement | done | M6 |
| M7 | minimizer | `ledger`: worker cost — spent, wasted, saved | done | M3 |

## Order

Wave 1: M1, M2, W1 — independent, start now
Wave 2: W2, W3 — verdict adapter + rule loading
Wave 3: M3, M4 — ledger + escapes (need verdicts in loom)
Wave 4: M5 — propose (needs escapes + rules)
Wave 5: M6 — apply (needs proposals)