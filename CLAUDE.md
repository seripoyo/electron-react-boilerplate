# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an **Electron desktop application** built on [electron-react-boilerplate](https://github.com/electron-react-boilerplate/electron-react-boilerplate) v4.6.0. It uses Electron + React 19 + TypeScript + Webpack.

## Common Commands

```bash
npm start              # Start dev (builds main bundle, then launches renderer dev server + Electron)
npm run build          # Production build (main + renderer concurrently)
npm run package        # Clean, build, then package with electron-builder (creates installer)
npm test               # Run Jest tests (requires build first: npm run build && npm test)
npm run lint           # ESLint check
npm run lint:fix       # ESLint auto-fix
npx tsc                # Type-check without emitting (used in CI)
```

**Run a single test**:
```bash
npx jest --testPathPattern="App.test"   # Run tests matching a pattern
```

**Dev sub-processes** (usually started by `npm start`):
```bash
npm run start:renderer   # Webpack-dev-server on port 1212
npm run start:main       # Watch-build main process + launch via electronmon
npm run start:preload    # Build preload script in dev mode
```

**Important**: Tests require built bundles to exist. Run `npm run build` before `npm test` if you haven't built yet. The CI pipeline runs: `npm run package` → `npm run lint` → `npx tsc` → `npm test`.

## Architecture

### Electron Two-Process Model

```
src/main/           # Electron main process (Node.js)
  main.ts           # Entry: creates BrowserWindow, IPC handlers, auto-updater
  preload.ts        # Context bridge: exposes typed ipcRenderer to renderer
  menu.ts           # Native menu (macOS + cross-platform variants)
  util.ts           # resolveHtmlPath: localhost:1212 (dev) or file:// (prod)

src/renderer/        # React renderer process (browser context)
  index.tsx          # React root mount, initial IPC ping
  App.tsx            # MemoryRouter with routes
  App.css            # Global styles
  preload.d.ts       # TypeScript declaration extending Window with electron API
```

### Context Bridge Pattern

The preload script (`src/main/preload.ts`) exposes a typed `electron` object on `window` via `contextBridge.exposeInMainWorld`. The renderer accesses IPC through `window.electron.ipcRenderer` — never imports Node.js modules directly. The `ElectronHandler` type is shared via TypeScript type imports in `preload.d.ts`.

### Build Infrastructure

```
.erb/
  configs/           # Webpack configs (base, main dev/prod, renderer dev/prod, preload, DLL)
  scripts/           # Build utilities (check-build-exists, clean, notarize, etc.)
  dll/               # Pre-bundled dependency DLLs for faster dev rebuilds

release/
  app/               # Electron app package root (has its own package.json)
    dist/            # Built output (main.js, preload.js, renderer.js)
  build/             # electron-builder output (installers, gitignored)
```

Webpack configs are split by target: `webpack.config.main.*.ts` for the main process (target: electron-main), `webpack.config.renderer.*.ts` for the renderer (target: web with electron context). The DLL build (`build:dll`) pre-bundles renderer dependencies for faster dev rebuilds.

### Key Paths

- **App entry for Electron**: `release/app/package.json` → `"main": "./dist/main/main.js"`
- **Dev server**: `http://localhost:1212` (renderer)
- **Webpack path constants**: `.erb/configs/webpack.paths.ts`

## Testing

- **Framework**: Jest + `@testing-library/react` + `jsdom` environment
- **Test location**: `src/__tests__/`
- **Jest config**: Inline in `package.json` (not a separate file)
- **Setup**: `check-build-exists.ts` validates built bundles exist before tests run

## Linting & Formatting

- **ESLint**: Extends `erb` config (airbnb-base + typescript-eslint)
- **Prettier**: Configured in `package.json` (`singleQuote: true`)
- **Config file**: `.eslintrc.js`

## Packaging & Distribution

electron-builder config is in `package.json` under `"build"`:
- **Mac**: arm64 + x64, hardened runtime, notarization
- **Windows**: NSIS installer
- **Linux**: AppImage
- **Auto-update**: GitHub Releases publisher
