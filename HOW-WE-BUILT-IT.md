# How StockSense was built

I built StockSense over a few days, working with AI coding agents. The agents wrote most of the code. I set the
scope, approved the plan, read every review and approved every merge. Each change took the path a small team
would use: an issue, a branch, a pull request, automated checks, an independent review and a squash merge.

This repository holds the documents; the code stays private (see the README for access). Files named below
without a link, such as `CLAUDE.md` or `CONTRIBUTING.md`, are in the private repository.

**In short**

- 72 pull requests merged, from #1 on Dec 4 to
  #94 on Dec 6.
- Written rules and CI checks kept the agents in scope; each review finding became a new rule or check.
- Eight QA rounds ended with 0 critical and 0 high findings open, a clean Claude Security scan at those levels, and
  a local pentest in which nothing got through.

The client brief is kept word for word in the private repository. The scope built on top of it is a written
plan, and the decisions behind it are in [`adr/`](adr/).

## 1. Plan first, then code

I started with a written plan, not with code. It fixed who the user is and what she decides each morning, the
client's own words on screen, the inventory math formula by formula,
synthetic data with planted stories
(a cheap but late supplier against an expensive but punctual one), and what stays out: real ERP data,
purchase-order writes, real email.

Five architecture decisions were written down before the code that depends on them:

| ADR | Decision | Why it matters |
|---|---|---|
| [0001](adr/0001-python-engine-single-source.md) | One Python engine is the only home of the inventory math | The nightly batch and the "what if" simulator cannot drift apart |
| [0002](adr/0002-ai-behind-provider-interface-free-tiers.md) | The AI sits behind one provider interface, on free tiers | Gemini first, Groq when Gemini fails or runs out of quota |
| [0003](adr/0003-read-only-ai-tools-no-free-sql.md) | The AI calls read-only typed tools, never free-form SQL | A prompt cannot make it write data or read another company's rows |
| [0004](adr/0004-rls-per-org-and-role-with-aal2-for-admin.md) | Row-level security per company and role, a second factor for admin | Access holds even for a path that skips the app |
| [0005](adr/0005-simulated-email-outbox.md) | The email digest is simulated and labeled so | Alerts can be shown without pretending to send them |

When the build had to choose something the plan left open, the choice went back into the plan with its reason.

## 2. How a change moved, and who reviewed it

Every change followed `CONTRIBUTING.md`: an issue with acceptance criteria, a branch with
Conventional Commits, a pull request on a fixed template, and a squash merge only after CI was green, the review
passed and I approved it.

Every agent read `CLAUDE.md` before any change. It tells the agent to check the brief and the plan
first and stop if a change maps to neither; to keep the inventory math in the engine and the AI on its read-only
role; to take library behavior from the installed source or official docs, not from memory; and to review its own
work before handing off: run every check, run a security review on the diff, and walk the build checklist line by
line with a proof for each one.

A self-review is not enough on its own. Pull requests were also read by a separate agent with fresh context,
which had not seen the work, against the issue, the plan and the checklist. The riskier changes (the engine,
sign-in, the CI checks) also got a read-only review from Cursor as a second, independent model.
A finding was fixed in the same pull request with a test, or became a new issue.

## 3. The guardrails

Rules only work if something checks them. The five strongest:

| Guardrail | What it does | Last result |
|---|---|---|
| App and engine tests | `vitest` for the app, the AI tools and the graded questions; `pytest` for the engine and data scripts | 1,317 and 378 passed, 0 failed (local run on Dec 9: CI is paused since Dec 7, so the checks run on the Mac before each merge) |
| Database tests | apply every migration to a fresh Postgres 16, then sign in as a viewer, an admin without the second factor and a member of a second company, and check what each can read and write | 322 assertions in 7 suites passed, same CI run |
| Graded AI questions | 37 cases: right tool, right products, figures within 1%, refusals, prompt injections, forged tool calls. Expected answers are read from the tools' own rows, never typed by hand | all pass offline in CI; live, see below |
| UI guard | every screen at nine sizes, light and dark, on the production build: axe, one `h1`, no sideways scroll, touch targets | 1,114 passed, 0 failed, no known failures |
| Secret scan | `gitleaks` over the full git history on every pull request and every push to `main` | no leaks |

The rest run on every pull request too: lint and type checks, migration order, environment variable names, a
server-secret check on the browser bundle, `actionlint`, and a repository hygiene check.

Live, the real models answered the same questions on demand. The final run with Gemini `gemini-3.5-flash-lite`
passed 27 of 29 cases; Groq passed 15 of 16 before it hit its quota. Reports are in [`evals/`](evals/ask-live-final-gemini.md).
On performance, Lighthouse on mobile (4× slower CPU), run locally, scored 98 to 100 on the main screens, with the slowest LCP at
2.47 s against a 2.5 s budget.

## 4. Mistakes caught, and the rule each one became

For every finding I asked which rule, test or CI check would have caught it before review, and added one if none
existed. The build checklist in `CLAUDE.md` grew this way:

| Found in | What happened | Rule or check it became |
|---|---|---|
| Engine (#8) | Non-finite numbers could reach the database; zero lead time was not refused | Impossible input is refused at the boundary |
| First deploy (#12) | Some API errors answered with an HTML page; `/api` had no security headers | Every API response is minimal JSON; headers on every route |
| Two-factor sign-in (#20) | Only the first verified authenticator was tried | Lists from an API are never read by index 0 |
| Sign out (#50) | The library's default sign-out ended every session of the shared demo account | Library contracts come from the installed source, cited as `file:line` |
| Repository (#47) | A local `node_modules` link reached `main` | The hygiene check (#53); `git add` by path only |

A mistake should be paid for once: after that, the next agent reads the rule first, or CI stops the change.

## 5. Security, built in rather than added

Security was part of the plan from the first day (the threat model is in `SECURITY.md`, in the private repository). Sign-in is
invite-only; the demo account is read-only; the admin account needs an authenticator code, checked in the server and
again in the database policies. Every table has row-level security by company and role. The AI calls nine typed,
read-only tools, at most 50 rows each, on a database role that sees only analytics views, and the server, not the
model, writes the "How I got this" section. Every signed-in page and API route sits behind one shared session
check. Ask and the simulator are rate-limited per user, and each request writes an audit row.

**Secrets.** API keys and database passwords live only in `.env.local` on my machine and in Vercel's environment
settings, never in the repository. The agents' rules forbid reading, printing or committing a secret. `gitleaks`
scans the full history in CI on every pull request and push, and the final QA ran it again locally over all 427
commits: no leaks. A CI step also fails the build if a server secret ever shows up in the browser bundle.

## 6. Quality assurance

Separate QA sessions tested the app in eight rounds, each one retesting every open finding. Together they logged 115
findings, numbered QA-001 to QA-158. Rounds 7 and 8 (Dec 9) retested the last fixes and the screens in light and dark. At the end, 0 critical and 0 high are open, and every medium is fixed or has a
written reason. Round 6 ran on the frozen code and added two things:

- **A Claude Security scan of the whole repository**: 44 of 44 researchers returned, 0 critical, 0 high, 6 medium
  and 4 low. Each was checked in the code and they became QA-145 to QA-151; the mediums were fixed in
  #90 or justified in writing.
- **A local pentest by three attackers**: 50 attempts on sign-in, sessions and admin two-factor; about 150 calls
  for other companies' data and viewer writes; about 90 probes on Ask, the API and the rate limits. Nothing got
  through.

The same round found no known vulnerabilities in 497 npm and 5 Python dependencies.

## 7. Known limits

- **Free AI tiers have quotas.** A busy minute can slow Ask or ask you to wait; Groq takes over when Gemini fails,
  but both run out.
- **The data rolls forward from one machine.** A scheduled job outside the hosting platform adds each new day and
  keeps the write key. If that machine is off, the data stays on the last day it rolled.
- **One shared reader role for the AI.** The AI's read-only database role is shared across companies in the
  prototype; production would use one per company.

What I would build next, ranked by how much of the brief's pain each step removes, is in
[`ROADMAP.md`](ROADMAP.md).
