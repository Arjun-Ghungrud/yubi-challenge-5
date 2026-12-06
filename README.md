# Yubi Challenge – Problem 5: Autonomous Portfolio Management System

Multi-agent management of **50 client accounts over a simulated 2-year horizon (504 trading days)** with
**zero compliance breaches and zero unsuitable trades**, proven by exact integer auditing, a fuzzed
compliance gate and a tamper-evident audit log. Pure Python standard library (only `pytest` for tests).

## Run (one command, ~15 s)

```
make run
```

Equivalent without `make` (works in Windows PowerShell and bash):

```
docker build -t yubi-p5 . ; docker run --rm yubi-p5
```

Without Docker (PowerShell):

```
$env:PYTHONPATH = "src"
python -m yubi_pm
```

Bash: `PYTHONPATH=src python3 -m yubi_pm`.
The run prints the benchmark tables, asserts every invariant (exit code 1 if any fails) and writes
`out/audit.jsonl` (hash-chained trail) and `out/results.json`.

## Tests (unit, edge-case, invariant, stress; 42 tests, ~25 s)

```
python -m pytest
```
In Docker: `docker run --rm yubi-p5 python -m pytest`.

## Architectural execution flow

```
Market (lazy, seeded, no look-ahead) ──► AnalystAgent ──► scores, market vol
                                                          │
Client IPS (hard limits) ──► construct(): feasible target weights (water-filling + capped allocation)
                                                          │
RiskAgent (drawdown / vol hysteresis) ─► defensive anchor │
                                                          ▼
                              ExecutionAgent: integer-lot atomic Basket (sells fund buys, ADV-capped)
                                                          │
                                       ┌──────────────────▼───────────────────┐
                                       │ Gate (veto): suitability, participation, turnover, │
                                       │ cash≥0/no short, no new/worse violation, buffer    │
                                       └──────────────────┬───────────────────┘
                                                Approval token ──► commit (ledger, audit log)
                                                          │
                              end of day: exact integer audit (independent implementation)
```

Daily per client: (1) mark-to-market + interest, (2) pending IPS change, (3) same-close **repair** if
drift entered the trigger tier, (4) withdrawals/contributions (full → partial → declined), (5) de-risk
transition or monthly rebalance, (6) EOD exact audit + NAV identity check.

## Layout

```
README.md            this file
SUBMISSION.md        technical write-up (<= 800 words)
Dockerfile           pinned base image + pinned requirements
requirements.txt     fully pinned (test runner only)
Makefile             run / local / test
src/yubi_pm/
  models.py          Asset, IPS, Portfolio, Order, Basket (money = integer paise)
  market.py          28-asset factor market, stress events, lazy generation
  clients.py         50 client IPSs, funding, scheduled life events
  construct.py       constraint-feasible target construction
  agents.py          Analyst, Risk, Execution
  compliance.py      rule engine, exact integer auditor, Gate (sole minter of Approval)
  ledger.py          cost model, atomic basket application, NAV identity
  simulation.py      orchestrator + policies (managed / unguarded / naive baselines)
  auditlog.py        hash-chained audit trail
  __main__.py        end-to-end runner
tests/               construct, rules, gate fuzz, ledger, simulation, stress, audit/determinism
```

## Hard rules enforced per client (IPS)

Risk suitability, asset/sector/class exclusions, credit-quality floor, single-name cap (sovereign/MMF/cash
exempt), equity sector cap, asset-class min/max bands (incl. min cash), liquidity buffer, no short,
no leverage, ADV participation cap, monthly turnover cap (discretionary trades), minimum account size.

## Notes

- Market data is synthetic and seeded (`seed=7` sample; other seeds are out-of-sample).
- Same seed ⇒ bit-identical audit-log head hash.
