# ADR-0001: One Python engine as the single source of inventory logic

## Status

Accepted — Dec 4, 2026

## Context

StockSense needs forecasts, safety stock, reorder points, reorder quantities, status rules, priorities and
supplier scores. The same math is needed in two places: a daily batch that stores results for every product, and
an interactive "what if" simulator that recomputes a single product with different parameters. Duplicating the
formulas in TypeScript and Python would let the two drift apart, and a wrong number in a purchasing tool costs
real money. The role also asks for Python and SQL skills.

## Decision

All inventory logic lives in one Python package made of small, pure, tested functions.

- The daily batch runs the engine and writes results to Postgres (`metrics_daily`, `recommendation_options`, …).
- The simulator is the **same engine**, exposed as a Python function on Vercel (`/api/simulate`) behind sign-in
  and a rate limit.
- The web app and the AI never compute inventory math; they read stored results or call the simulation API.

## Consequences

- One copy of each formula: a fix lands everywhere at once, and a single test suite (`pytest`, properties such as
  "quantity ≥ MOQ" and a locked "golden day") covers it.
- The app depends on a Python runtime on Vercel and on a second language in the repo.
- Simulation latency includes a function cold start; acceptable for a prototype.
- The AI can only quote engine results, which makes its numbers checkable.

## Alternatives considered

- **Port the formulas to TypeScript for the simulator.** Rejected: two implementations to keep in sync.
- **Compute everything in SQL.** Rejected: Holt-Winters and the supplier cost model are awkward and hard to unit
  test in SQL.
- **Let the AI do the math.** Rejected: language models are unreliable at arithmetic and results would not be
  reproducible or testable.
