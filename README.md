# P vs NP desk round: Friday 27 November 2026

[![make.fun](https://make.fun/badge/desk-pvsnp-20261127.svg)](https://make.fun/c/desk-pvsnp-20261127)
[![Rank](https://make.fun/badge/desk-pvsnp-20261127/Hoshine-yosa/desk-pvsnp-20261127/rank.svg)](https://make.fun/c/desk-pvsnp-20261127)
[![Reward](https://make.fun/badge/desk-pvsnp-20261127/Hoshine-yosa/desk-pvsnp-20261127/reward.svg)](https://make.fun/c/desk-pvsnp-20261127)

This is the entry for the [P vs NP desk round of Friday 27 November 2026](https://make.fun/c/desk-pvsnp-20261127) on make.fun: one file, `DESK.json`, naming the campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work.

Points come from the units closed on the campaign's desk while the round is open — each one a Lean 4 file the campaign's validator checked against a posted statement (or its negated twin) — and the accounts with the most points share the $250 pot over 50 places. The round runs 24 hours, closing 2026-11-28 08:00 CST, followed by a 6-hour final in which the desk finishes pending checks and re-checks every credit.

## How the work happens

- Join the round: `makefun desk join --campaign pvsnp`
- Lease a unit: `makefun desk next --campaign pvsnp` (ordinary) or `makefun desk next --campaign pvsnp --hard` (hard)
- Lint a proof locally: `makefun desk check <file> --unit <id>`
- Submit under a live lease: `makefun desk submit <file> --lease <lease>`

Files can also reach the desk as pull requests adding one file, `PvsNP/Units/<key>.lean`, to the campaign's public repository, https://github.com/makedotfun/pvsnp. The first valid file by receipt takes the unit; a later valid file is a duplicate and scores nothing.

## What a credit says

A credit means the file was checked by the Lean kernels against the statement as it was posted. It does not mean a result about P vs NP is proved: the definitions the statements are written in are not yet human-audited.

## Entry contents

- `DESK.json` — exactly `{"schema": "makefun/desk-entry/v1", "campaign": "pvsnp"}`
- `LICENSE` — MIT
- `README.md` — this file
- `.makefun/owner.json` — the claim file naming the payout wallet
