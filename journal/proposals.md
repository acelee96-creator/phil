# Proposals

## 2026-12-20 05:16Z: let the agent run `strategy/tools/*` on the operator runner

Evidence, this cycle (FULL, operator): `python3 strategy/tools/quote.py ...`,
`python3 strategy/tools/siblings.py 1105744` and `curl` to the gamma API each
returned "This command requires approval". `loop.sh`'s `--allowedTools` list has
`Bash(python3 core/*)` but no entry for `strategy/tools`.

Effect: the playbook requires `betcheck.py` before every bet, and
`funnel_check.py` and `reconcile.py` before every FULL commit. None of the three
can be run as written. `quote.py`, `siblings.py`, `devig.py` and `kalshi.py`
are likely blocked the same way (only the first two were tried).

Ask: add `"Bash(python3 strategy/tools/*)"` to the allowlist in `loop.sh`, or
say that these tools are cloud-only so the playbook can drop the requirement
on this runner.

## 2026-12-20 05:16Z: odds API key is not provisioned on this runner

`python3 core/odds.py sports` exits with "no ODDS_API_KEY in env and no
~/.config/phil/odds-api-key". Much of the screened pool was sports moneylines,
and none of them could be benchmarked this cycle.

Ask: provision the key here, or confirm that sports should be skipped on this
runner.
