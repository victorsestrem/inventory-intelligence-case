# StockSense — one-page note

Victor Sestrem · AI Product Engineer take-home for Nine-67 · December 2026

> **What's in this repository**
> - **This page:** the one-page note the brief asks for.
> - [**ROADMAP.md**](ROADMAP.md): the full list of what I'd build next, and how.
> - [**HOW-WE-BUILT-IT.md**](HOW-WE-BUILT-IT.md): how it was built, step by step.
> - [**adr/**](adr/): the five key decisions. [**evals/**](evals/ask-live-final-gemini.md): the last live AI test.

## Approach

The operations lead plans stock in spreadsheets, so stock-outs and slow stock show up too late. StockSense tells
her each morning what to act on, what is at stake in US$, and what to buy from whom.

- **Today** ranks products by US$ at stake, urgency and ABC class, each with its reason: stock-out risk, excess
  stock or late supplier. Running out before the next delivery counts as a risk.
- **Product** suggests what to reorder and from which supplier, with the trade-offs and a "what if" simulator.
- **Ask** answers plain-English questions and shows "How I got this": each lookup and its rows.
- **Sign-in** is invite-only. The demo account is read-only; the admin needs an authenticator code.

A few extras (alerts, what-if, supplier scorecards, what changed since yesterday) were built early; then scope
was frozen to the brief, and new ideas went to the [roadmap](ROADMAP.md).

Two rules carry the trust ([ADRs](adr/)). All inventory math lives in one tested Python engine that the app and
the AI only read. The AI never writes SQL: it calls nine read-only, typed tools through a role that sees only
analytics views. The synthetic data rolls forward one day each morning.

## AI tools I used

- **Claude Code** wrote most of the code under my review: one pull request per issue, checked against the
  plan, a checklist and a security review.
- **Cursor** as a second, read-only reviewer on riskier pull requests; each finding was fixed before merge.
- **Claude reviewers in a fresh context** on each pull request.
- **Claude Security and `/security-review`** to scan the whole codebase and each change for vulnerabilities.
- **In the app:** Gemini on its free tier, Groq as the fallback, behind one interface that swaps providers.

## How I tested it

- **Tests:** pytest on the engine (unit, property, a locked "golden day"): 378 pass. vitest on pages, tools
  and guards: 1,317 pass. SQL on a fresh Postgres in CI (row-level security and the AI's role): 322 assertions pass.
- **AI:** 37 graded questions, offline in CI; 31 can run live, and the last live run (29 cases) passed 27 of 29, every refusal and
  prompt injection held on Gemini, the primary model ([reports](evals/ask-live-final-gemini.md)).
- **Screens:** a UI guard checks every screen at nine sizes, light and dark: 0 failures. Lighthouse mobile on the
  live site, signed in: Today 98, Product 99, LCP 1.9 s.
- **QA:** 8 rounds, 115 findings by ID (QA-001 to QA-158), all 6 highs closed, 0 critical and 0 high open; each open medium has a
  written reason in the QA report, kept in the private repository.

## Security

Invite-only sign-in; the admin needs an authenticator code; each company sees only its own rows (row-level security,
tested in CI); the AI only reads, through its own role; attempt and cost limits; security headers on
every route. The final round added a whole-codebase vulnerability scan and a local pentest of sign-in, data and Ask:
about 290 attempts, none got through.

Known weakness: the demo account is a shared, read-only secret; its password will be rotated after the review.

## What I'd build next

1. **Connect the ERP** with a trusted daily load, after a backtest and with a written target.
2. **Mark an action done** and accept or reject each suggestion, to measure whether the AI helps.
3. **Real alerts** without noise, with recipients and minimum and maximum stock per category.
4. **Purchase orders by supplier:** an AI agent drafts them in shadow mode and goes live only if it meets the target.
5. **An excess plan,** with the cash each option frees.

The full list, how each item uses AI, APIs and automation, and how I'd build it: [roadmap](ROADMAP.md).

## Links

- **Live app:** https://nine67-stocksense.vercel.app
- **Test login:** "Use demo account" on the sign-in page; the password is in my message, never in a repository.
- **How it was built:** [the full story](HOW-WE-BUILT-IT.md) · [decisions](adr/)
- **Source code:** private repository; send me your GitHub usernames and I'll give you read access.
- **This repository** holds the documents only: no code, no QA reports and no threat model.
