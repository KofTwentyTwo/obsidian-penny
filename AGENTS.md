# obsidian-penny

Level: Installed by others

Read [AGENTS.workflow.md](AGENTS.workflow.md) before starting. The project rules there apply to every agent.

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/typescript.md`.

## Commands

```bash
npm ci && npm run typecheck && npm run lint && npm test
```

## Map

`src/` separates editorial processing from Obsidian integration. `test/` holds fixtures and `esbuild.config.mjs` bundles the plugin.

## Traps

Keep manuscripts and provider calls out of tests. Inspect the build script before bundling because it may copy output to a local vault.

## Differences

The forge names `develop` as the default branch. Use it as the base for new work unless the project specifies a different target.
