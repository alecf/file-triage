# Agent instructions

This file holds every rule for coding agents working in this repository.
`CLAUDE.md` only imports it; add new rules here, not there.

## Project

`file-triage` is a TypeScript CLI that clusters files by OpenAI embeddings
(HDBSCAN) and lets the user triage them interactively. Source lives in
`src/`; see `ARCHITECTURE.md` for the design.

## Tooling

- Package manager: Bun (`packageManager` in `package.json`). Use `bun install`,
  `bun run <script>` and `bunx`. Do not use npm, pnpm or yarn, and do not add
  their lockfiles.
- Linter and formatter: Biome (`biome.json`). Do not add ESLint or Prettier.

## Before you commit

Run, and fix what fails:

```bash
bun run lint
bun run check-types
bun run test
bun run build
```

CI (`.github/workflows/ci.yml`) runs the same commands.

## Code review before every pull request

Before opening a pull request, run `/code-review` on the change in a fresh
subagent, one that has not seen your work on it, so the review is not
anchored on your own reasoning. Fix the findings it confirms, or say in the
pull request description why one was left as is. Do this before every pull
request, however small.
