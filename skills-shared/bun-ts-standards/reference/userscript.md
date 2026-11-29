# Archetype Reference: Standalone TypeScript Userscript

Use alongside `method.md` when building a self-contained browser userscript
bundled as an IIFE via Vite.

---

## Architecture & Directory Layout

```text
src/
├── main.ts            # Entry point: adapter lookup, lifecycle bootstrap
├── types.ts           # Shared interfaces (SiteAdapter, settings, etc.)
├── core/              # Pure logic (fetcher, storage, extractor/naming, etc.)
├── ui/                # Encapsulated Shadow DOM UI + inline styles/SVGs
└── sites/
    ├── index.ts       # SITE_ADAPTERS registry & findAdapter()
    └── <site>.ts      # Per-site SiteAdapter implementations
tests/
├── unit/              # Unit tests for src/core/* and pure UI logic
├── adapters/          # Contract tests verifying adapters against HTML fixtures
├── fixtures/<site>/   # Minimal sanitized HTML snapshots
└── e2e/               # Local mock HTTP server + Playwright specs injecting dist/*.user.js
dist/
└── <name>.user.js     # Built & committed userscript (never hand-edited)
```

---

## Single Source of Truth for Userscript Metadata

Generate the `// ==UserScript==` header in `vite.config.ts` from `package.json`
and `SITE_ADAPTERS` in `src/sites/index.ts`:

- Derive `@version` from `package.json` (`import pkg from './package.json' with { type: 'json' }`).
- Derive `@match` and `@connect` by deduplicating across `SITE_ADAPTERS`.
  Prefer explicit per-adapter `@connect` hostnames over `@connect *`.
- Prepend the header in a `generateBundle()` plugin targeting `.user.js` chunks.
- Vite library build settings:

```ts
build: {
  target: 'es2022',
  minify: false,
  outDir: 'dist',
  emptyOutDir: true,
  lib: {
    entry: 'src/main.ts',
    name: 'MyUserscript',
    formats: ['iife'],
    fileName: () => 'my-userscript.user.js',
  },
}
```

- Commit `dist/<name>.user.js` whenever `src/` changes so `@updateURL` /
  `@downloadURL` raw GitHub links stay current.

---

## Standard `scripts/build.sh` & `scripts/run_tests.sh`

Provide both scripts under `scripts/` (passing `shellcheck`, `set -euo pipefail`):

- `./scripts/build.sh`: builds the userscript (`(none)` → `bun run typecheck && bun run build`, `-w|--watch` → `bun run dev`, `-h|--help`).
- `./scripts/run_tests.sh`: runs `bun install --frozen-lockfile && bun prune`, then `bun run verify` (or `bun run check && bun run test && bun run build` when `SKIP_E2E=1`).

```bash
#!/bin/bash
# scripts/build.sh
set -euo pipefail

REPO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
cd "$REPO_ROOT"

if ! command -v bun >/dev/null 2>&1; then
  echo "Error: bun is not installed or not in PATH." >&2
  exit 1
fi

MODE="${1:-build}"
case "$MODE" in
  build|-w|--watch) ;;
  -h|--help)
    echo "Usage: ./scripts/build.sh [--watch|-w | --help|-h]"
    exit 0
    ;;
  *)
    echo "Error: unknown option '$MODE'" >&2
    exit 1
    ;;
esac

if [[ ! -d "$REPO_ROOT/node_modules" ]]; then
  bun install
fi

case "$MODE" in
  build)       bun run typecheck && bun run build ;;
  -w|--watch)  bun run dev ;;
esac
```

```bash
#!/bin/bash
# scripts/run_tests.sh
set -euo pipefail

REPO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
cd "$REPO_ROOT"

if [[ "${1:-}" == "-h" || "${1:-}" == "--help" ]]; then
  echo "Usage: [SKIP_E2E=1] ./scripts/run_tests.sh"
  exit 0
fi

if ! command -v bun >/dev/null 2>&1; then
  echo "Error: bun is not installed or not in PATH." >&2
  exit 1
fi

bun install --frozen-lockfile
bun prune

if [[ "${SKIP_E2E:-}" == "1" ]]; then
  bun run check && bun run test && bun run build
else
  bun run verify
fi
```

---

## Security & DOM Discipline

- **Zero external runtime dependencies**: Bundle everything into the single
  `.user.js`; no `@require` scripts or CDN stylesheets. Inline SVGs for icons.
- **Encapsulated Shadow DOM**: Mount UI inside a dedicated host element with
  `attachShadow({ mode: 'open' })` so host site CSS cannot bleed in or out.
- **No `eval` / no untrusted `innerHTML`**: Build DOM nodes with
  `createElement` / `textContent` and validate extracted URLs via a safe URL
  resolver (`http:` / `https:` only).
- **Shadow DOM keyboard handling**: Inspect `evt.composedPath()` so typing in
  inputs inside the ShadowRoot never triggers global hotkeys.

---

## Playwright E2E Configuration

- Always run `bun run build` before `bun run test:e2e` because E2E specs inject
  the compiled `dist/<name>.user.js`.
- Avoid hardcoding a machine-specific browser path in `playwright.config.ts`;
  allow override via environment variable:

```ts
import { existsSync } from 'node:fs';
import { defineConfig } from '@playwright/test';

const executablePath =
  process.env.CHROME_PATH ||
  (existsSync('/bin/google-chrome') ? '/bin/google-chrome' : undefined);

export default defineConfig({
  testDir: './tests/e2e',
  timeout: 30_000,
  retries: 0,
  use: {
    headless: true,
    launchOptions: executablePath ? { executablePath } : undefined,
  },
  reporter: 'list',
});
```
