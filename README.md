# @hackariens/electron

![Version](https://img.shields.io/github/v/tag/hackariens/electron)

Electron app template from Hackariens.

## Prerequisites

- [Node.js](https://nodejs.org/) 24 (see `.nvmrc`)
- [Task](https://taskfile.dev/) (for lint tasks)
- Git (clone with submodules)

## Setup

```sh
git clone --recursive git@github.com:hackariens/electron.git electron
cd electron
git submodule update --init --recursive
npm install
```

Copy `.env.example` to `.env` if you need to override Taskfile variables (optional).

## Run

```sh
npx electron apps/main.js
```

## Build

Builds are driven by the root `electron-builder.json` (output `dist/`):

```sh
npx electron-builder --config electron-builder.json
# or platform-specific:
npx electron-builder --linux --config electron-builder.json
npx electron-builder --win   --config electron-builder.json
npx electron-builder --mac   --config electron-builder.json
```

On Linux CI, wrap with `xvfb-run -a`.

> Note: there is no `npm run build` script at the root.
> `apps/package.json` build scripts are stale.

## Lint

```sh
task lint:all   # yaml + markdown + GitHub Actions
task lint:yml
task lint:md
task lint:action
```

Requires the Task CLI; `actionlint` needs Go (auto-installed if missing).

## Release

```sh
npm run release   # release-it; requires branch "main"
```

## Structure

```text
apps/          Electron main process (main.js) + renderer (index.html)
electron-builder.json   Build config (root)
Taskfile.yml            Task runner entrypoint
taskfiles/              Git submodule (shared taskfiles — do not edit here)
```

## License

MIT © koromerzhin
