# Orbit Infrastructure, LLC

Orbit builds **Orbit** – an academic planning platform for universities and their students.

We give students three tightly integrated tools:

- A **degree audit** that checks every requirement against their real transcript.

- A **four‑year planner** for laying out their full path to graduation.

- A **schedule builder** for assembling each semester without time conflicts.

For advisors, department heads, and deans, Orbit surfaces cohort‑level analytics, projected course demand, and degree‑progress health so they can help more students graduate on time with less busywork.

---

## Live deployments

- **Student app:** `orbitu.app` (multi‑institution entry point)

- **UMD deployment:** `umd.orbitu.app`, `orbitumd.com`

- **Demo:** `demo.orbitu.app` (pre‑seeded UMD CS demo), `start.orbitu.app` (blank planner)

- **University / investor site:** `orbituniv.com`

Each university runs on the same multi‑tenant architecture: adding a new institution is a data change, not a code fork.

---

## Tech stack

- **Frontend:** React 18 · TypeScript · Vite · Tailwind

- **Monorepo:** Turborepo + pnpm workspaces

- **Backend:** Supabase (Postgres + Auth + Row‑Level Security)

- **Infra:** Vercel (multi‑project, shared repo)

- **Data:** Scrapers + ingestion pipeline for university catalogs and course data

See the Orbit architecture and onboarding docs in the main `orbit` repo for a full tour.

---

## Working with Orbit

- We prioritize **real student impact** over vanity features.

- We care about **performance** (fast course search, snappy schedule interactions).

- We invest heavily in **developer ergonomics**: typed APIs, clear architecture docs, and a consistent design system.

If you're interested in collaborating, open an issue in the main `orbit` repo or reach out to Jake directly.
