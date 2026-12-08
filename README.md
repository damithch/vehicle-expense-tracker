# Vehicle Expense Tracker — Implementation Plan

Dec 8, 2026 · Damith Chandrathilake

## Summary

We ship a working version to the client in about 2 weeks, then open it to many users in weeks 3 to 4. The product is a web app where vehicle owners and drivers log fuel, daily trips and services by kilometre, see totals for any date range, get km-based service reminders, and scan old notebook pages into the system.

- Users sign in with Google and each user sees only their own vehicles.
- Notebook scanning uses the Gemini API to read handwriting; the user checks each line before it is saved.
- Stack: Next.js on Vercel, Neon Postgres with Neon's managed Better Auth, Drizzle ORM, Gemini Flash.
- The current prototype (shared web page) already proves the calculations and the scanning flow; its data moves into the new database on day 1.

## Tech stack

Neon with its built-in Better Auth covers the database and Google sign-in in one service, so there is no separate auth server to run.

| Part | Choice | Why |
|---|---|---|
| Database | Neon Postgres | Free plan: 1 GB storage and 100 CU-hours per project per month; scales to zero after 5 minutes idle |
| Sign-in | Neon Auth (managed Better Auth) with Google | Users and sessions live in our own database (`neon_auth` schema); Free plan allows up to 60,000 monthly active users |
| ORM and migrations | Drizzle ORM + drizzle-kit | Type-safe queries; migrations kept in Git |
| App | Next.js (App Router), Tailwind, shadcn/ui | Server actions for writes; quick forms and tables |
| Notebook scanning | Gemini API, `gemini-2.5-flash` to start | Reads handwriting from photos; $0.30 per 1M input tokens and $2.50 per 1M output tokens on the paid tier |
| Validation | Zod | One schema checks forms, server actions and Gemini's output |
| Hosting | Vercel | Deploys on every push to `main` |
| Tests and CI | Vitest + GitHub Actions | Tests the km, litre and reminder maths on every push |

- Google sign-in in production needs our own Google OAuth client; Neon's shared one is for development only.
- Gemini model is set in an environment variable, so we can try the cheaper `gemini-3.1-flash-lite` ($0.25 in / $1.50 out per 1M tokens) without code changes.
- Client data goes through the paid Gemini tier. On the free tier, Google may use requests to improve its products; on the paid tier it does not.
- Notebook photos are not stored in phase 1. They are read, the rows are saved, and the image is discarded. Keeping photos (Vercel Blob or Cloudflare R2) is a phase 2 option.

## Architecture

One Next.js app in layers, each calling only the one below; the km and litre maths sits in its own module with no dependencies, so it is tested in isolation.

Code is grouped by feature, so adding a log type later is one new folder:

```
src/
  app/                    routes only (thin)
  features/
    fuel/                 actions.ts, service.ts, repository.ts, schema.ts, components/
    trips/                same shape
    services/             same shape
    reminders/            service.ts
    scan/                 service.ts, gemini-adapter.ts
    workspaces/           membership checks used by every action
  domain/calc.ts          priceOn, litres, kmSinceLast, kmPerL, rangeTotals, nextDue
  domain/calc.test.ts
  db/schema.ts            Drizzle tables
  lib/auth.ts             Neon Auth server helpers
```

- **One guard everywhere:** every server action loads the session, then the user's workspace, then checks the vehicle belongs to it before doing anything else.
- **No abstractions for later:** plain functions per file; the layer rule is the only rule.

## Data model

Every vehicle belongs to a workspace, and every query is filtered by the signed-in user's workspace membership; that one rule is what keeps many users' data apart.

| Table | Key fields | Notes |
|---|---|---|
| `neon_auth.*` | users, sessions, accounts | Managed by Neon Auth; we only read the user id |
| `workspaces` | id, name, owner_user_id | One is created automatically at first sign-in |
| `workspace_members` | workspace_id, user_id, role (owner, driver) | Drivers can add entries but not edit or delete old ones |
| `vehicles` | id, workspace_id, name, plate, default_fuel_type, reminders (jsonb) | Reminders = list of `{item, interval_km, enabled, last_km_override}` |
| `fuel_logs` | id, vehicle_id, date, station, odometer_km, value_rs, fuel_type, price_per_l?, litres?, needs_check, source, created_by | price_per_l and litres are optional overrides; otherwise worked out from fuel_prices |
| `trips` | id, vehicle_id, date, route, odometer_end_km, needs_check, source, created_by | One row per day |
| `services` | id, vehicle_id, date, odometer_km, work_done, place, cost_rs, tags (text[]), needs_check, source, created_by | Tags drive the reminders: oil, align, air, fuelf, tune, brake, tyre, other |
| `fuel_prices` | id, effective_from, fuel_type, price_rs, supplier | Shared by all users; maintained by us; CPC by default |
| `scan_jobs` | id, vehicle_id, created_by, model, status, extracted (jsonb), created_at | Keeps what Gemini returned, for review and for checking accuracy |

- Money is stored as `numeric(12,2)` and odometer as integer km.
- `source` is `manual` or `scan`, so scanned rows can be found and audited later.
- `needs_check` marks rows the user still has to confirm, the same as the "Please check" flag in the prototype.
- Isolation is enforced in the repository layer in phase 1. Postgres Row Level Security on `workspace_id` is added in phase 2 as a second guard; Neon Auth's data works with RLS.

## Notebook scanning flow

Gemini only proposes rows; nothing reaches the logs until the user confirms it line by line.

1. **Upload.** The user picks one to five photos of fuel, trip or service pages on their phone. The browser shrinks each to about 1,600 px on the long side before upload.
2. **Extract.** A server action sends the photos to Gemini with a fixed prompt and a JSON schema (structured output): kind, date, station or route, odometer, value, items, cost, tags, and a list of fields it is unsure of.
3. **Validate.** Zod checks the reply. Dates without a year get the current year, or last year if that would land in the future. Odometer and money are cleaned to plain numbers.
4. **Match.** Each row is checked against the vehicle's logs; a row with the same date and odometer is marked "Already in the log" and skipped by default.
5. **Review.** The user sees one card per row with editable fields; unsure fields are highlighted. Buttons: Save, Skip, and Save all new.
6. **Save.** Confirmed rows are written with `source = scan`. The raw Gemini output stays in `scan_jobs` so wrong readings can be traced and the prompt improved.

- **Accuracy target:** test on the client's three notebook photos first; every row must come out right after the review step, and we track how many fields users had to correct.
- **Cost guard:** at most 20 scans per user per day in phase 2, so one account cannot run up the Gemini bill.
- **Failure:** if Gemini times out or returns bad JSON, the user gets "Try again" and can always type the rows by hand.

## Timeline

The client gets a working app in two weeks; the multi-user product follows two weeks later.

Phase 1 cuts everything the client does not need on day one: no driver logins, no CSV export, no stored photos.

### Phase 1 is done when the client can:

- [ ] Sign in with Google and see the notebook data already loaded
- [ ] Add a fuel fill and see price, litres, km since last fill and km/L
- [ ] Pick a date range and see litres, rupees, km, cost per km and km/L
- [ ] See each service reminder with km to go
- [ ] Scan a notebook page and confirm or skip each line

### Phase 2 adds

Driver invites with add-only rights, Row Level Security, odometer checks, CSV export, scan limits, a landing page, Google OAuth app verification before public launch, and a super admin dashboard for us to track sign-ups, active users, vehicles, scans, Gemini spend and errors across all workspaces (admin access by a `platform_admins` table, never by workspace role).

## Costs, risks and decisions

Running costs start near zero; the one fixed cost for a paid, multi-user product is Vercel Pro at $20 per developer seat per month.

| Item | Phase 1 (one client) | Phase 2 (many users) |
|---|---|---|
| Neon | Free plan, $0 | Launch plan, pay per use: $0.106 per CU-hour, $0.35 per GB-month |
| Neon Auth | Included, up to 60,000 monthly active users | Same |
| Gemini (`gemini-2.5-flash`, paid tier) | About $0.003 per photo (estimate: ~2,000 input and ~800 output tokens) | Same per photo; capped at 20 scans per user per day |
| Vercel | Hobby for the demo | Pro, $20 per developer seat per month |
| Google OAuth client | Free | Free; Google's app verification needed before public launch |

### Risks

- **Handwriting misread.** Gemini will get some names and numbers wrong. *Fallback:* every row goes through the review step, and manual entry always works.
- **Wrong odometer typed.** One typo breaks the km totals. *Fallback:* block a reading lower than the last one, and warn on a jump over 1,500 km.
- **Fuel prices go stale.** CPC revises prices monthly. *Fallback:* an admin page to add a price row in a minute; Lanka IOC and Sinopec fills use the per-entry price.
- **Free-tier limits.** Neon Free stops writes past 1 GB per project. *Fallback:* the upgrade to Launch keeps the same connection string, with no data migration.
- **Scope creep from the urgent deadline.** *Fallback:* phase 1 ships without drivers, CSV export or photo storage.

### Decisions needed from the client

- [ ] Whose accounts host it (Neon, Vercel, Google Cloud): the client's or ours?
- [ ] Does the driver get his own login in phase 1, or only the owner?
- [ ] Which fuel types and service intervals does the client want as defaults?
- [ ] Is it fine that notebook photos are not kept after scanning?
- [ ] For the public product: free with limits, or a monthly fee?

## Sources

- Neon plans: Free plan limits, Neon Auth monthly active users
- Neon Auth overview: Google sign-in, `neon_auth` schema
- Neon Free plan FAQ: what happens past 1 GB
- Neon pricing FAQ: Launch plan rates
- Gemini API pricing: model prices, free-tier data use
- Vercel Hobby plan: Pro seat price
