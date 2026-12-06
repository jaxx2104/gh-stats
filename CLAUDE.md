# gh-stats

A `gh` extension (Bun + TypeScript) that prints repository statistics. Usage and install are in `README.md`; checks are `bun run check`, `bun run typecheck` and `bun test` (the same steps as `.github/workflows/ci.yml`).

<!-- claude-md-principles -->

## Single source of truth

Each fact lives in one place; everything else points there. A copy drifts when one side is edited, and then nobody knows which is right.

- Design reasons and numbers go in the file's header comment and constants
- Tool versions: `mise.toml` and `package.json`. Lint and format: `biome.json`. Types: `tsconfig.json`
- Usage and install steps are `README.md`. Change it in the same commit as the behaviour
- When two places disagree, decide which is the source, fix it, and delete the copy or make it point there

## Determinism vs judgment

Only rules without exceptions move into checks; taste stays judgment.

- The boundary is the data shape in `src/types.ts`: fetching fills it, the formatters in `src/formatters/` only read it. Machine-readable output (JSON) is tested; how the terminal view looks is judgment
- A reported bug gets a test in `tests/` in the same change that fixes it

## Writing CLAUDE.md

Policy: https://code.claude.com/docs/en/best-practices.

- Write only decisions not in the repo (what the user decided) and what reading the code misses. History is in git log, reasons in file headers
- A rule that is not kept becomes a test or a Biome rule. If nothing can fail for it, say so
- Do not stack emphasis
- Commit messages in English, conventional commits, the why in the body
- No skills yet. A skill under `.claude/skills/` holds only judgment criteria and the reasons the code lacks, and puts when to read it in `description`
