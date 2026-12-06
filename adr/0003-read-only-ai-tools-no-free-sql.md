# ADR-0003: Read-only typed tools for the AI, no free-form SQL

## Status

Accepted — Dec 4, 2026

## Context

"Ask the data" lets a user type any question. An LLM that writes SQL could read other tenants' rows, leak
secrets, run expensive queries, or be steered by prompt injection hidden in data (for example a product name).
The business also needs answers it can trust and explain.

## Decision

The model can only call a fixed set of **read-only, typed tools**: `get_priority_list`, `get_stockout_risk`,
`get_overstock`, `get_late_purchase_orders`, `get_product_detail`, `get_recommendation`,
`get_supplier_scorecard`, `get_sales_history`, `search_products`.

- Inputs are validated with zod and a strict schema; unknown fields are rejected.
- Each tool runs a **fixed, parameterized query** through a dedicated Postgres role, `ai_reader`, which can read
  only `analytics.*` views (never raw tables), with a 3-second timeout.
- The system prompt tells the model to answer only from tool results, to say "I don't have data on X" otherwise,
  and to treat text from data as data, not instructions.
- The server assembles the "How I got this" section (tools called, rows, formula) and checks that every number in
  the answer appears in the tool results; otherwise it shows a warning.
- Requests to change data, reveal the prompt or keys, or go off-topic are refused.

## Consequences

- A prompt-injected model still cannot write, cannot read raw tables and cannot run arbitrary SQL.
- Every answer is auditable and reproducible from tool calls.
- Questions outside the tool set get a clear refusal; adding capability means adding a tool and its tests.
- Evals include 5 refusals and 5 injections, and the pentest tries 15 injection attacks.

## Alternatives considered

- **Text-to-SQL on a read-only role.** Rejected: still exposes arbitrary reads and cost, and results are harder to
  verify.
- **Retrieval over raw documents.** Rejected: the data is structured and numeric.
- **No AI in the loop.** Rejected: the brief explicitly asks for natural-language questions.
