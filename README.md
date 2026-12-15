# Squad Six

Picks fair 6-a-side teams for the office game. Choose the twelve who turned up, get three
proposals, everyone votes.

## How the teams are chosen

Jev (TypeSafe AI) is a *decision* model: it answers typed questions (yes/no, pick one, score)
with calibrated probabilities. It does not write text and is weak at arithmetic, so the
harness in `src/server/jev-harness.ts` splits the work:

1. **measure** (code): try all 462 ways to split 12 into 6 + 6, keep ~10 near-even, distinct ones
2. **judge** (Jev): score each candidate "one-sided → dead even" and "does it look stacked?"
3. **compare** (Jev): pick the best game out of all candidates
4. **decide** (code): rank on those answers, keep the top three

Every step is stored and shown under "Как реши Jev" on the match page. Jev is reached
through OpenRouter (`OPENROUTER_API_KEY`, model `~typesafe/jev-latest`). Without the key,
the app uses arithmetic only and says so.

Ratings are admin-only. Rules and vocabulary: see `GLOSSARY.md`.

## Stack

TanStack Start (Router + server functions) · TanStack Query · TanStack Form · TanStack AI
(`decide()` + `@tanstack/ai-openrouter`) · Neon Postgres · Tailwind v4 + shadcn/ui (`radix-rhea`
preset), Outfit + Onest · deployed on Vercel (Nitro).

## Run

```bash
cp .env.example .env.local   # fill in the values
pnpm install
pnpm dev
```

Schema: `db/schema.sql`. Placeholder roster: `db/seed.sql`.

## Check

```bash
pnpm lint        # Biome (ultracite); pnpm fix applies its fixes
pnpm typecheck   # TypeScript 7
pnpm test        # Vitest with coverage; fails below 90% on any metric
pnpm ci:local    # all three, as CI runs them
```

`pnpm install` sets up the git hooks (lefthook): Biome on staged files before a commit,
commitlint on the message, and `pnpm ci:local` before a push. CI runs the same checks on
every pull request and on `main`. Tests never reach the database, OpenRouter or a weather
API: the server functions, `sql` and `fetch` are mocked. Agent and contributor notes:
`AGENTS.md`.

## Later

Players' own sign-in; anonymous peer ratings; rating suggestions from results.

## Migrations

```bash
DATABASE_URL=… node scripts/migrate.mjs db/002_signups.sql
```

## Deploy

Live at https://squadsix.ventsislavnikolov.com (also https://squadsix.vercel.app). Every push to `main` on
[github.com/ventsislavnikolov/squadsix](https://github.com/ventsislavnikolov/squadsix)
deploys to production (Vercel project `squadsix`).

## Commits and releases

Commits follow [Conventional Commits](https://www.conventionalcommits.org), with an
optional gitmoji in front: `✨ feat: forecast card`, `fix(match): wrap the buttons`.
A git hook (lefthook) checks the message when you commit, and a workflow checks every
pull request.

When `main` moves, [semantic-release](https://semantic-release.org) reads the commits
since the last tag and cuts a release: `fix` and `perf` make a patch (1.0.1), `feat` a
minor (1.1.0), a `!` after the type or a `BREAKING CHANGE:` footer a major (2.0.0).
`chore`, `docs`, `refactor` and the rest release nothing. It writes `CHANGELOG.md`,
tags the commit and opens a GitHub Release. Vercel skips the deploy for the changelog
commit. The format lives in `commit-format.mjs`.
