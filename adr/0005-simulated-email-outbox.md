# ADR-0005: Simulated email outbox

## Status

Accepted — Dec 4, 2026

## Context

The value of StockSense is "know before it's too late", which means alerts must reach people, not only wait in an
app. A prototype with fictional data must not send real email, and needs no email provider, domain or
deliverability setup. At the same time, faking delivery would be misleading.

## Decision

- A daily digest (7:00 ET) is rendered as ready-to-send HTML and stored.
- An **Email outbox** page shows exactly what *would* be sent, with a visible label: **"Simulated — not sent
  (demo)"**.
- Sending sits behind a small interface; turning on a real provider is a configuration change (environment
  variable), not a rewrite.
- The in-app bell and Settings → Alerts (types, days of notice, manual minimum, minimum US$, digest time) are the
  real, working channel.

## Consequences

- No email infrastructure, cost or spam risk; the full alert flow is still demonstrable and testable.
- The UI is honest about what is simulated.
- Real delivery (and Slack/Teams) is on the [roadmap](../ROADMAP.md) as a small, well-defined next step.

## Alternatives considered

- **Send real email with a free provider.** Rejected: needs a domain and real recipients for fictional users.
- **Skip email entirely.** Rejected: the brief is about learning early; a digest shows the idea.
- **Show a mock without a label.** Rejected: misleading.
