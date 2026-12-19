# Repository guide

## Ownership

This package owns wikilink parsing, rendering, and optional filesystem/frontmatter resolution. Site content, application routing, and business behavior belong to consumers.

## Applicable skills

Before planning, implementation, testing, or review of relevant work, load and apply `open-source-quality-steward` in your own session for reusable package or public API work.

## Framework documentation

For markdown-it-dependent parser or renderer decisions, every role, including architecture and review roles, must read the relevant markdown-it API documentation and source for the lockfile-resolved version (currently `markdown-it@14.3.3`). Check `package.json`'s `peerDependencies.markdown-it` range (`^14.3.1`) separately: it defines public compatibility, while the lockfile records the local development version and does not prove that the full peer range is tested.

## Source map and contracts

`src/index.ts` is the package entry point. `src/` contains parser and resolver behavior; `docs/`, `package.json`, and API reports define the published usage contract. Preserve distinctions between syntax parsing and optional filesystem resolution.

## Verification

The assigned check role is `ts_vue_check`. Use `pnpm@10.33.0` from the package metadata. Existing checks include `pnpm run format:check`, `pnpm run lint`, `pnpm run typecheck`, `pnpm run test:run`, `pnpm run build`, `pnpm run api:check`, and `pnpm run package:lint`. Do not run `format:write` or install dependencies.

## Agent responsibilities

Resolve agents and skills by ID through OpenCode discovery. Read references relative to the loaded skill's base directory.

| Step or responsibility                                | Agent source                        |
| ----------------------------------------------------- | ----------------------------------- |
| Primary-owned steps and decisions                     | `primary`: [AGENTS.md](./AGENTS.md) |
| Research report required before complexity assessment | `scout`                             |
| Approved review remediation                           | `fixer`                             |
| Specialist review (optional)                          | `review`                            |
| Independent report synthesis                          | `review-consensus`                  |
| Repository verifications                              | `ts_vue_check`                      |
| Execute required checks                               | `ts_vue_check`                      |
| Review-fix verification only                          | `verify`                            |
| Test-value review                                     | `test-value-review`                 |
