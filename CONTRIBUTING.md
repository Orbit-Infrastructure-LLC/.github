# Contributing to Orbit

Thanks for your interest in Orbit! This document explains how we work and how you can contribute effectively.

Most active development happens in the main `orbit` monorepo. This `.github` repository provides org‑wide documentation and defaults.

---

## How we work

- **Single monorepo:** All app code lives in `orbit/` (Turborepo + pnpm).

- **Types first:** We rely heavily on TypeScript and shared types packages.

- **Student‑first:** Changes are prioritized by impact on real students and advisors at live institutions (currently UMD first).

Before starting larger work, please open an issue or discussion in the relevant repo so we can confirm scope and fit.

---

## Getting started

1. **Pick an issue**

   Look for issues labeled `good first issue` or `help wanted` in the `orbit` repo, or open a new issue describing what you'd like to work on.

2. **Set up the dev environment**

   Follow the onboarding and setup docs in the `orbit` repo (local Supabase, pnpm, Vercel config, etc.).

3. **Create a branch**

   Use descriptive branch names like:

   - `feat/schedule-conflict-warnings`

   - `fix/degree-audit-geneds-edge-case`

   - `infra/improve-ci-caching`

4. **Run checks locally**

   Before opening a PR, please run:

   - `pnpm typecheck`

   - `pnpm lint` (if configured)

   - `pnpm build` (for larger changes)

---

## Pull requests

- Keep PRs focused: one logical change per PR.

- Include a short summary in the PR description:

  - What changed

  - Why it changed

  - Any user‑visible impact

- Call out:

  - Schema changes / migrations

  - Backwards‑incompatible changes

  - Any manual steps needed for reviewers

We prefer incremental, reviewable PRs over giant "big bang" changes.

---

## Coding guidelines

- Use **TypeScript** for new frontend and shared packages.

- Favor **pure functions** and small modules in `lib/`.

- Keep React components small and mostly presentational; push business logic into hooks or services.

- Follow the existing **Tailwind + design system** tokens rather than ad‑hoc styling.

- Add or update tests where sensible, especially around the requirement engine and scheduling logic.

---

## Security and student data

Orbit touches real academic data. When in doubt:

- Never log or share real student identifiers in public channels.

- Treat production credentials and Supabase keys as sensitive.

- Follow the guidance in `SECURITY.md` for reporting any vulnerabilities.

Thanks again for helping Orbit grow.
