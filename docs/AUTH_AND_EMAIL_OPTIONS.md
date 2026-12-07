# Authentication & Email: Options and Decision Notes

**Status:** decision pending. Documented on 2026-12-07 so we can return to it later.

## Problem

1. **Password-reset emails are rate-limited.** Supabase's built-in email sender is meant for testing only and allows about **2 emails per hour**, too few for real use.
2. **The free-tier Supabase projects pause after inactivity.** After about a week with no activity a project is paused, and the app stops working until someone restores it manually. This contributed to the DEV/PROD outage in December 2026.

## Key insight

**Every option needs an external email sender** (SMTP or API), such as Resend, Brevo or Amazon SES. Neither Supabase nor Spring can deliver email reliably on its own. Self-hosted Supabase has no email sender either. So the choice is about *who runs authentication and the database*, not about email.

Self-hosting the full Supabase stack on the VPS was considered and **rejected**:
- It's about 10 containers (Postgres, GoTrue, PostgREST, Realtime, Storage, Kong, Studio, …) and needs several GB of RAM. The 4 GB VPS already runs two JVMs (1 GB each).
- It would move all of Supabase's maintenance (backups, upgrades, patches) to us, for little benefit: the app uses only Supabase Auth and Postgres.

## Option A: Supabase (cloud) + Resend (custom SMTP)

Keep Supabase for authentication and the database; send emails through an external SMTP provider.

| | |
|---|---|
| Code changes | None (configuration only) |
| Effort | ~30 minutes |
| Cost | Free (within free-tier limits) |

**Pros**
- Supabase builds and maintains the security-critical parts (password hashing, tokens, brute-force protection, sessions).
- No database operations work: Supabase handles backups, upgrades and patches.
- User data lives off the VPS, so it survives a VPS failure.
- OAuth providers (Google, GitHub), magic links and a user-management dashboard are available.

**Cons**
- Free-tier limits: pausing after inactivity (mitigated by a keep-alive), a database size cap of about 500 MB, and at most 2 free projects.
- Dependence on a vendor (pricing, outages, plan changes).
- Part of the configuration lives outside the repo (URL settings, email templates, SMTP).
- Auth internals can't be debugged.

**Steps**
1. Create an account with an email provider (e.g. Resend), add the domain `robm15.eu` and publish the DNS records it gives you (mainly DKIM).
   - The domain already receives mail through Proton (MX, SPF, DKIM, DMARC). There must be **only one SPF record**: merge the provider's `include:` into the existing record instead of adding a second one.
   - DMARC is strict (`p=quarantine; adkim=s; aspf=s`). The provider must sign with DKIM for `robm15.eu` (aligned), or the emails will land in spam.
2. Supabase (both projects) → **Authentication → SMTP Settings**: enable custom SMTP, sender e.g. `noreply@robm15.eu`.
3. Supabase → **Authentication → Rate Limits**: raise the email limit.
4. Add a **keep-alive**: a scheduled GitHub Actions workflow that runs a trivial query against each Supabase project weekly, so they never pause.

## Option B: Spring Security + Postgres on the VPS (+ Resend)

Replace Supabase: run Postgres as a container on the VPS and implement authentication in the Spring Boot app.

| | |
|---|---|
| Code changes | Large: new auth module, frontend login/registration rewrite, data migration |
| Effort | Several days, including testing |
| Cost | Free (uses the existing VPS) |

**Pros**
- Full control: everything is in the repo and on our server, with no vendor, pausing or plan limits.
- Simpler architecture: one backend and one database to debug.
- Lower latency: the database sits on the same machine as the app.
- High learning value (Spring Security, JWT, reset-token flows).
- A Postgres container is light (roughly 100–300 MB RAM).

**Cons**
- **Auth security is our responsibility:** rate limiting, token expiry, secure single-use reset tokens, avoiding account enumeration.
- **Database operations are ours:** automatic **off-site** backups (e.g. a nightly `pg_dump` to cloud storage), Postgres upgrades and monitoring.
- **A single point of failure:** a VPS failure without off-site backups loses all user data. (The VPS provider has already migrated the server once, which changed its IPv6 address.)
- Migration work: existing users and data must be moved. Supabase stores passwords as bcrypt hashes, which Spring's `BCryptPasswordEncoder` should be able to verify, so users could keep their passwords. **This needs verifying.**

**Scope sketch (if chosen)**
- A `users` table, registration, and a login endpoint issuing JWTs (replacing `SupabaseJwtService` validation).
- Password reset (token table, emails via Resend), email verification.
- Rate limiting on auth endpoints.
- Frontend: replace `supabase-js` login/registration/reset with calls to our own API.
- A Postgres container in the deploy workflows, a volume for data, and an off-site backup job.
- A migration script for `auth.users` and the app tables.

## Current recommendation

- **Short term: Option A.** It fixes both real problems (the email limit and pausing) in under an hour, with no code risk. That fits a portfolio MVP with few users.
- **Later: Option B** if we want the learning experience, the free-tier limits start to hurt, or we want to drop external dependencies. Treat it as a separate project, with off-site backups from day one.

## Related docs

- [SUPABASE_PASSWORD_RESET_SETUP.md](SUPABASE_PASSWORD_RESET_SETUP.md): Supabase URL configuration and the reset email template
- [SUPABASE_EMAIL_CONFIRMATION.md](SUPABASE_EMAIL_CONFIRMATION.md)
