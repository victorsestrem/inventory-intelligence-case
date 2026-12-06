# Roadmap

The client asked for four things: a priority view, a way to ask the data, a recommendation, and a login
(brief). Only the brief becomes code or a promise. Every other idea lands here, and nothing on this
page is built unless the first section says so.

## Built around the brief

These support the four items and are in the live app:

| Built | How it serves the brief |
|---|---|
| **Supplier ranking** (Suppliers page) | Backs the supplier choice in the recommendation with a score: on-time rate, delay, price, lead time |
| **What changed since yesterday** (Today) | Part of the morning view: what is new since the last run |
| **"What if" simulator** (Product page) | Shows the trade-offs of the recommendation: a supplier delay, another supplier, a service level, a promotion |
| **Alert bell, Alerts page and a simulated daily email** | "Learns about it too late": the email is shown in the app, labeled "Simulated — not sent (demo)" |

## What I'd build next, in order

Ordered by how much of the brief's pain each item removes: "The operations team plans inventory in spreadsheets.
Popular products run out of stock, slow products tie up cash, and the team learns about both too late."

**The rule for AI in every item:** AI explains, drafts and proposes. It does not calculate or decide: the numbers
come from the engine ([ADR-0001](adr/0001-python-engine-single-source.md)), and every order, email or date change
goes through a person. **Measure before automating:** nothing goes live on its own without a written target.

### First

- **Backtest:** run the engine's buying rule over the client's last 12 months and count the stock-outs and the
  idle cash it would have avoided. It proves the value before any build.
- **Connect the ERP:** a two-week pilot on **one category, with a written target**. Four read-only sources, once
  a night: sales, stock, purchase orders with their lines, and supplier per product (minimum order, case size,
  lead time). The load can run twice without duplicating, and **each day's forecast is frozen** from day one so
  its error can be measured later. 🤖 AI suggests which ERP field maps to which column; a person checks it.
- **Ready for real use:** company sign-in (SSO) and bulk invites; a paid AI plan with no training on the data, a
  **daily spend cap**, and an app that keeps working if the AI is down; a staging environment and a tested backup.

### The list

🤖 AI · 🔌 API · ⚙️ automation or engine math · Effort: S = days · M = 1–3 weeks · L = 3–6 weeks

| # | Item | How | Effort |
|---|---|---|---|
| 1 | **A daily load you can trust:** off a single machine, alerts when it fails, shows "data from yesterday" when late, and stops before the engine if stock does not balance (yesterday + received − sold) or does not match the ERP | ⚙️ · 🔌 | M |
| 2 | **Mark an action done, with an owner,** and **accept, edit or reject** every suggestion with a one-tap reason. An action that touches another team (a discount, a transfer between channels) goes ahead only with that team's yes | ⚙️ · 🤖 groups the reasons | M |
| 3 | **Proof of value:** forecast error, money saved (on a formula agreed with finance), and minutes from opening the app to the last action each morning | ⚙️ | M |
| 4 | **Real alerts, without noise:** each role picks what it receives; minimum, maximum and target per category; SMS for urgent ones only; one digest instead of ten alerts | 🔌 · ⚙️ | M |
| 5 | **Purchase orders by supplier:** the engine builds the plan within the week's budget, with minimum orders and full cases. An agent drafts the order and the email. **Shadow mode** for two weeks, with a screen that compares each draft with the real order; it goes live only if it meets the target (e.g. 95% with no quantity change). Then the order reaches the ERP with a unique number, so it never lands twice | ⚙️ · 🤖 · 🔌 | M–L |
| 6 | **Excess plan:** pause buying, move stock between channels (with sales' yes) or discount (with finance's yes), with the cash each option frees | ⚙️ · 🤖 explains | M |
| 7 | **Track every delivery:** the supplier's confirmation is compared with the order **before** it ships; then the shipping notice, tracking, and the late-delivery rate the engine already keeps per supplier | 🔌 · 🤖 reads the confirmation | M |
| 8 | **Better forecasts for slow and irregular products,** and a chance of running out instead of a single date. A method changes only if the backtest improves | ⚙️ in the engine | M |
| 9 | **A more reliable Ask:** "Ask about this product", follow-up questions, each week's real questions become test cases, and a model change ships only if it passes them. Block an unbacked number (today it warns) once tests show it does not block right answers | 🤖 | S–M |
| 10 | **Sell-through by channel:** first a map of each retailer's product codes; then each retailer's and the website's sales and stock, a minimum reserved for the website, and the promotion calendar | 🔌 · ⚙️ | L |
| 11 | **A view per role:** purchasing, finance, sales, the website team and the warehouse see and filter their part | ⚙️ | S–M |

### More ideas, one line each

Expiry dates and lots · retailer penalties in US$ · 🤖 phantom stock becomes the day's count list · 🤖 import the
team's spreadsheet · export the list and the drafts to Excel · 🤖 supplier price lists read from email · 🤖 AI
drafts the note to a retailer when a delivery will be late · a payment calendar for finance · the week's incoming
volume for the warehouse · end of life and last buy · several warehouses.

## Security for the AI and the automations

- Supplier text reaches the AI **only as typed fields** (SKU, price, date), never the whole email next to its
  instructions. Hidden-injection cases run in the tests, next to normal emails that must not be blocked.
- Email through Microsoft Graph from **one mailbox only**, and only as drafts. Secrets in a vault, rotated.
- Every approval works **once**, re-checks the person, the role and 2FA, and is written to the audit log, in
  Teams too.
- One outbox for email, Teams and the ERP, with a duplicate-proof key and a dead-letter queue that alerts someone.
- An **off switch for the agent**, per company, that works at once. A daily spend cap with an alarm.
- Fake copies of the ERP, Graph and Teams to test errors, timeouts and repeated messages.

## How I'd build it

The brief does not say where the client runs. Assuming Microsoft 365 and Azure, in phases, for a small team:

- **Phase 1:** a scheduled job on Azure Container Apps for the load, sign-in through Microsoft Entra ID, and Azure
  OpenAI as one more provider behind the existing interface
  ([ADR-0002](adr/0002-ai-behind-provider-interface-free-tiers.md)), with a small model for lookups and a larger
  one for explanations.
- **The purchase-order agent:** a new tool in the same loop as Ask, with a new ADR, a drafts table with row-level
  security, and a role that can only create drafts. No second agent engine.
- **The engine** stays in Python, with statsforecast for forecasts and OR-Tools for the order plan within budget.
- **Phase 2, when there is volume:** a queue (Service Bus), Microsoft Graph and a Teams card.

## Appendix

**Engineering:** end-to-end tests of whole flows · a parity test between the formulas on screen and the engine · a
signed-in production timing of Ask · Prettier, a coverage threshold and a dependency audit in CI.

**Left out:** barcode scanning · an AI summary that repeats the numbers · favorites · a revenue-at-risk chart ·
expedited freight · a second language · offline use.

## Out of scope for the prototype

Real ERP, purchase-order writes, multiple warehouses, ML forecasting, real email, a second language, drag-and-drop
layout, built Azure/Fabric components, and agents that draft POs.
