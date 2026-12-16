# Retired experiments

Short log of experiments removed from this repo. The code stays in git history behind an annotated tag (`archive/<name>-<year>-<month>`); old source is not copied into archive folders.

Revive: `git checkout -b revive/<name> archive/<name>-<year>-<month>`.

---

## Decision Loop (2026-02-01 – 2026-12-16)

**Tag:** `archive/decision-loop-2026-12` (last `main` before removal, `352a52a`)

**Purpose:** a daily decision journal. Each day you would:
- name the one thing that matters
- frame the problem: what, why, who, and the constraints
- lock exactly one decision, with its assumptions and the practical change it implies

The aim was a searchable log of past decisions, built over time.

**What was built** (alpha, at `loop.fyrk.no`)
- A separate Astro 5 SSR app in `apps/decision-loop/`, with React islands and Tailwind 3. It had its own `package.json` and lockfile and was not part of the root build.
- Hosted on the Cloudflare Pages project `decision-loop`, built from this repo with root `apps/decision-loop`.
- Its own Supabase project, with two tables:
  - `day_entries`: one row per user and date.
  - `decision_locks`: one row per entry, immutable once locked, with an optional share token.
- Auth started as a magic link and moved to email and password.
- Features:
  - a daily view
  - a log with a calendar view
  - Markdown export
  - read-only sharing of a locked decision through a token
- Tests covered lock immutability, Markdown export and share access.
- Not linked from the FYRK.no navigation. The `decision-loop` feature toggle was `off`.

**Why it was retired**
- No real use. The Supabase project had been paused for inactivity.
- The owner decided no data needed to be kept. Deleting the Supabase project without a backup is approved, to be done after this removal is merged and fyrk.no is verified (not yet done when this was written).
- It carried a second framework stack, its own database and auth, and a Pages project that rebuilt on every push and Dependabot branch: 527 deployments for an unused alpha.
- It overlapped with Beslutningsloggen (`/beslutningslogg`), which needs no account, storage or backend and exports to Markdown.

**Lessons**
- **Start without accounts.** A personal practice tool started with accounts and a database. A local-first or export-first version (like Beslutningsloggen) would have tested the habit hypothesis without auth, storage or a second deployment target.
- **Separate apps cost more than they look.** A separate app inside the site repo still cost CI, Dependabot and Pages builds on every change to the site.
- **Infrastructure work crowded out the product loop.** Of the 17 commits after the first one, 8 went to auth flows and SSR/runtime configuration and 5 to UI polish. None were driven by usage data. The product loop itself (one locked decision a day) was never measured.

**Reviving it requires:**
- a new Supabase project, built from `apps/decision-loop/supabase/migrations/001_initial_schema.sql`
- the env vars `SUPABASE_URL`, `SUPABASE_ANON_KEY` and `SUPABASE_SERVICE_ROLE_KEY`, plus the `PUBLIC_*` variants
- a Cloudflare Pages project with root `apps/decision-loop`
- a DNS name
