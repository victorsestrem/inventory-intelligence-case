# ADR-0004: Row-level security per org and role, with AAL2 for admin

## Status

Accepted — Dec 4, 2026

## Context

Reviewers need a simple sign-in, but the app should demonstrate production-grade access control. A shared demo
account is a weak secret; an admin account must be strongly protected. Checking permissions only in application
code is fragile: any path that talks to the database directly (PostgREST with the anon key, a forgotten route)
would bypass it.

## Decision

Authorization is enforced **in the database** with Postgres row-level security, and again in server-side guards on every signed-in page.

- Every table has RLS enabled, scoped by `org_id`; `anon` reads nothing.
- Two roles: `viewer` (read-only; may write only its own alert preferences) and `admin`.
- **Admin requires an authenticator-app second factor.** Policies check the session's `aal` claim, so an `aal1`
  token cannot touch admin data even if it reaches the database directly; the server-side guards also refuse `aal1`
  for an admin.
- Public sign-up is disabled (invite only); generic error messages; attempt limits counted in Postgres before
  Supabase Auth is called; `httpOnly` session cookies; an audit log of Ask and simulation requests.
- A second organization exists in the seed purely to test cross-tenant isolation.
- Each barrier has an automated test (viewer cannot write, org A cannot read org B, `ai_reader` cannot read raw
  tables, admin without `aal2` is blocked).

## Consequences

- Defense in depth: a bug in a route does not become a data leak.
- Policies add complexity and must be tested; the `aal` claim format and TOTP flow must be verified against the
  Supabase documentation during the build.
- The shared demo account stays a known weakness, mitigated by read-only access, synthetic data and rotation after
  the review.

## Alternatives considered

- **Authorization only in application code.** Rejected: bypassable by direct database access.
- **2FA enforced only in the UI or middleware.** Rejected: not a real barrier.
- **Single role for everyone.** Rejected: no demonstration of least privilege.
- **Separate database per tenant.** Rejected: overkill for a prototype.
