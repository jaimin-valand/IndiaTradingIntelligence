# Development status

## Done

- Eleven skill functions in `src/iti/skills.py`: opening-range scan, headline triage, entry check, exit plan, budget sizing, risk check, close-only backtest, paper order, price alert, earnings growth and disclosure-row parsing.
- A command-line tool (`iti`) for budget sizing, exit planning, risk checks, paper-order simulation and backtesting.
- Unit tests for the skill functions (`pytest -q`).
- No third-party runtime dependencies: the toolkit uses only the Python standard library.

## Not built yet

- Market-data integration, scheduled jobs and a dashboard.
- Real news and filing retrieval.
- Broker connectors. Orders are simulated only.
- An independent security review. The project is not production-ready.
