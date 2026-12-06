# ADR-0002: AI behind a provider interface, on free tiers

## Status

Accepted — Dec 4, 2026

## Context

The app needs an LLM for "Ask the data" and a daily morning brief. This is a prototype for a fictional company
with synthetic data, so paid usage is not justified, but free tiers have rate limits and can fail during a demo.
Model names and limits change often.

## Decision

- All model calls go through one internal **provider interface** (generate, stream, tool-calling).
- **Gemini** (free tier) is the primary provider; **Groq** (free) is the fallback on rate limit or error.
- The provider and model are chosen by environment variables; the exact model is picked during the build and
  checked against the provider's documentation.
- Free-tier mitigations: a 1-hour cache for identical questions, example questions warmed before the demo, and a
  screenshots of each step as a last resort.
- The morning brief is generated once a day and stored, not on every page view.

## Consequences

- Zero AI cost; swapping providers (or moving to Claude through Azure at a customer) is a configuration change
  plus one adapter.
- Behavior can differ slightly between providers, so evals (37 graded questions) run against the interface.
- Free-tier data-use terms are acceptable only because all data is synthetic.
- Availability depends on free quotas; the fallback and cache reduce, but do not remove, that risk.

## Alternatives considered

- **Paid Anthropic or OpenAI API.** Rejected for this prototype: unnecessary cost.
- **Local open-source model.** Rejected: weak tool-calling and hard to host on Vercel.
- **A single provider with no fallback.** Rejected: one rate limit would break the demo.
