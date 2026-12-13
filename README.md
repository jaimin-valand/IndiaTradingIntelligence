# IndiaTradingIntelligence

An offline-first Python toolkit for market research and simulation-only paper trading. It covers eleven research tasks: opening-range scanning, news triage, entry timing, exit planning, backtesting, risk checks, position sizing, paper orders, price alerts, earnings arithmetic and disclosure-row normalisation.

## Status: early baseline

This is a small, deliberately explicit first version.

- **Simulation only.** The broker module does not connect to Alpaca, IBKR or any other broker, and it cannot submit or cancel real orders. No brokerage credentials are needed.
- **Simple by design.** News triage uses keywords. Disclosure tracking normalises rows you pass in and does not fetch filings. Earnings analysis is arithmetic on supplied values. The backtest is a basic close-only moving-average simulation.
- **Not advice.** Nothing here is a prediction or investment advice. Results leave out realistic transaction costs and other market frictions unless stated.

## Requirements

Python 3.10+; runtime uses only the standard library. Tests use `pytest`.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install -e .
python -m pip install pytest
pytest -q
```

## Examples

```bash
iti budget --account 5000 --max-loss 50 --entry 100 --stop 95
iti exit-plan --entry 100 --stop 95 --reward-risk 2
```

Create `order.json`:
```json
{"symbol":"ABC","side":"buy","qty":5,"entry":100,"stop":95}
```

Check and simulate (never sends an order):
```bash
iti risk-check order.json --max-loss 25
iti paper-order order.json
iti paper-order order.json --approve
```

Backtest example requires a JSON array of positive close prices:
```bash
iti backtest closes.json --fast 3 --slow 5
```

## Safety principles

- There is no live trading path in this version.
- An explicit `--approve` flag only marks a simulated order accepted; it does not contact a broker.
- Every order must pass risk checks in this implementation.
- Validate all data and results independently before making decisions.
- Never commit API keys or other secrets to source control.

## Remaining work before production use

Real data adapters, robust exchange calendars/time zones, point-in-time data controls, event/news source verification, corporate-action handling, realistic backtest execution and costs, persistent audit trails, portfolio-level exposure limits, duplicate/idempotency handling, monitoring, dependency/security scanning, and a full independent review remain out of scope. Do not use this baseline for live trading.
