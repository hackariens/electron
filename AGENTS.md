# AGENTS.md

Electron app template (`@hackariens/electron`). Root owns the build config; `apps/` holds the renderer/main source; `taskfiles/` is a git submodule of shared Taskfiles (do not edit).

## Setup

- Clone with submodules: `git clone --recursive ...` then `git submodule update --init --recursive`
- Node version pinned in `.nvmrc` = 24 (CI uses `node-version-file: .nvmrc`). Install/use Node 24 before running.
- Install: `npm install` at repo root. `apps/` has its own `package.json` but root is the one used for builds.
- `.env` is optional (loaded by Taskfile via `dotenv: ['.env']`); `.env.example` is empty. Copy only if needed.

## Commands

- Lint (all): `task lint:all` — runs `lint:yml`, `lint:md`, `lint:action`. Requires Task CLI. `actionlint` auto-installs via `go` (needs Go). `yaml-lint`/`markdownlint-cli` run via `npx`. `lint:md` needs a root `.markdownlint.json` (copy from `taskfiles/.markdownlint.json`) and lints all `*.md` including `CHANGELOG.md` and `AGENTS.md`.
- Lint single: `task lint:yml`, `task lint:md`, `task lint:action`.
- Build (root, the working way): `npx electron-builder --config electron-builder.json` (or `--linux`/`--win`/`--mac`). CI builds from root with platform flags and `xvfb-run -a` on Linux. Do **not** trust README's `npm run build` (no root build script) nor `apps/package.json` build scripts (they reference `electron-builder.json` relative to `apps/`, where it doesn't exist).
- Release: `npm run release` (release-it) — requires branch `main`, runs `task lint:all` in `before:init`, bumps version, runs `auto-changelog`.

## Structure

- `apps/main.js` — Electron main process entry (`nodeIntegration: true`, opens DevTools). `apps/index.html` — renderer.
- `electron-builder.json` (root) — appId `com.hackariens.electron`, output `dist/`, excludes `src/**/*` and `node_modules`.
- Root `package.json` `main` = `apps/main.js`.
- No tests exist; CI `test` job only caches Electron binaries. `jscpd` is a devDep but has no script.

## Gotchas

- `taskfiles/` is a submodule; edits there belong to the upstream `koromerzhin/taskfiles` repo.
- `.release-it.json` requires branch `main`; `develop` is the default working branch.
- `apps/index.html` contains typos (`document. rite`, `process.versions. hrome`) — pre-existing template bugs; fix if touching.
- Electron 44.x, electron-builder 26.x.
