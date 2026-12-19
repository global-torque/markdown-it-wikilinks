# Repository guide

## Ownership

This package owns wikilink parsing, rendering, and optional filesystem/frontmatter resolution. Site content, application routing, and business behavior belong to consumers.

## Applicable skills

Before planning, implementation, testing, or review of relevant work, load and apply `open-source-quality-steward` in your own session for reusable package or public API work.

## Source map and contracts

`src/index.ts` is the package entry point. `src/` contains parser and resolver behavior; `docs/`, `package.json`, and API reports define the published usage contract. Preserve distinctions between syntax parsing and optional filesystem resolution.

## Verification

The assigned check role is `ts_vue_check`. Use `pnpm@10.33.0` from the package metadata. Existing checks include `pnpm run format:check`, `pnpm run lint`, `pnpm run typecheck`, `pnpm run test:run`, `pnpm run build`, `pnpm run api:check`, and `pnpm run package:lint`. Do not run `format:write` or install dependencies.
