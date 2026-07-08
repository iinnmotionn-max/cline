# AGENTS.md

## Cursor Cloud specific instructions

This monorepo uses **bun 1.3.13** (installed at `~/.bun/bin`; Node 22 is available globally). The startup update script runs `bun install` at the repo root, so dependencies are already present. Standard scripts live in the root `package.json`; deeper SDK guidance is in `sdk/AGENTS.md` and `.clinerules/`.

### Running / building the CLI (`apps/cli` — the main runnable product)
- Dev run (no build needed; resolves the SDK from source): `bun run cli -- <args>`, e.g. `bun run cli -- --version` or `bun run cli -- doctor`.
- Global CLI flags (`--data-dir`, `-P/--provider`, `--cwd`, `--json`) must come **before** the subcommand.
- Build: `bun run build:sdk`, then `bun -F @cline/cli build`. The bundled output `apps/cli/dist/index.js` must be run with **`bun`, not `node`** — externalized OpenTUI/`react-reconciler` ESM deps fail under node.
- `cline config` and the interactive TUI require a real TTY.

### Running a real agent task
- Requires an LLM provider/API key. The run default provider is `cline`; select another with `-P <id>`.
- `cline auth -b/--baseurl` is not persisted in this version. To point at a custom OpenAI-compatible endpoint, set `baseUrl` in `<data-dir>/settings/providers.json`. For an offline end-to-end test, run against a local mock OpenAI-compatible server (stream `tool_calls` for the `editor` tool with `{path,new_text}`, then a text-only turn with `finish_reason: "stop"` to complete in act mode).

### Lint / typecheck / test
See root `package.json` scripts: `bun run lint` (Biome), `bun run types` (typecheck all), `bun run test:unit` (fast unit suites), `bun run test` (all). Tests need no network or database (session storage is local SQLite).

### Commits
`.husky/pre-commit` runs **gitleaks** (not preinstalled in this environment) plus lint-staged; commit with `git commit --no-verify` if gitleaks is unavailable.

### VS Code extension (`apps/vscode`)
Requires protobuf codegen first (`cd apps/vscode && bun run protos`); the CLI/SDK need no proto step. Linux integration tests need the GUI libraries listed in `CONTRIBUTING.md` plus `xvfb`.
