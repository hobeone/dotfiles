# Bun & TypeScript Project Standards — Method

Harness-neutral. An adapter `SKILL.md` loads this file and binds every
angle-bracketed verb used below to its own tools.

Use this skill when bootstrapping a new Bun/TypeScript project, auditing an
existing one for drift, or adding a Bun-built frontend/userscript to a repo.
Read the matching archetype guide in `reference/` with ⟨read⟩ when working on:

- **Go-embedded Svelte 5 SPA**: `reference/svelte-go-embed.md`
- **Standalone TypeScript userscript**: `reference/userscript.md`

---

## Assess the Project

Before proposing or making changes, inspect the target directory with ⟨read⟩
and ⟨run⟩:

1. Check `package.json`, `bun.lock`, `tsconfig*.json`, `vite.config.ts`,
   `vitest.config.ts`, `knip.json`, `.npmrc`, and `.gitignore`.
2. Check for `AGENTS.md` (plus `CLAUDE.md` / `GEMINI.md` symlinks),
   `scripts/build.sh`, `scripts/run_tests.sh`, `Dockerfile`,
   `.github/workflows/`, and `renovate.json`.
3. Verify `bun --version` is available in `PATH` with ⟨run⟩.
4. Identify the project archetype (plain Bun/TS package, Go-embedded Svelte 5
   SPA, or standalone TypeScript userscript) and read its reference file if
   applicable.

When auditing an existing project, present concrete gaps and confirm which
changes to apply with ⟨ask-user⟩ before overwriting project configs or scripts.
When creating or updating files, use ⟨write⟩ and ⟨edit⟩.

---

## Universal Bun & TypeScript Contract

### 1. Runtime, Lockfile, and Dependency Hygiene

- **Bun-only**: Commit `bun.lock`. Never commit `package-lock.json`,
  `pnpm-lock.yaml`, or `yarn.lock`.
- **ESM + private**: Set `"private": true` and `"type": "module"` in
  `package.json` (omit `"private"` only for published packages).
- **`devDependencies` for bundled apps**: For SPAs and single-file bundles
  (userscripts, static sites), put all dependencies in `devDependencies` so
  there are zero undeclared runtime dependencies.
- **Deterministic sync in gates and CI**: Always sync dependencies before
  running verification gates:

```bash
bun install --frozen-lockfile
bun prune
```

- **`.npmrc` rule**: Only include `.npmrc` with `engine-strict=true` if
  `package.json` also declares an `"engines"` field (e.g., `"bun": ">=1.2"`).
  Do not keep an orphan `engine-strict=true` with no `"engines"` field.

### 2. Canonical `package.json` Scripts

Every Bun/TS project exposes this uniform script surface so local habits,
`AGENTS.md`, and CI stay identical across repos:

```json
{
  "scripts": {
    "dev": "vite dev",
    "build": "vite build",
    "typecheck": "tsc --noEmit",
    "check:unused": "knip",
    "check": "bun run typecheck && bun run check:unused",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage",
    "verify": "bun run check && bun run test && bun run build"
  }
}
```

Archetype adjustments:

- **Svelte / SvelteKit**: `typecheck` runs `svelte-kit sync && svelte-check --tsconfig ./tsconfig.json`
  (or `svelte-check --tsconfig ./tsconfig.app.json && tsc -p tsconfig.node.json`
  for plain Svelte + Vite without SvelteKit).
- **Watch-mode bundles (userscripts/libs)**: `dev` runs `vite build --watch`.
- **Playwright E2E**: Add `"test:e2e": "playwright test"` and append
  `&& bun run test:e2e` to `verify` (always after `bun run build` so E2E runs
  against fresh output).

### 3. TypeScript Strictness Floor

Minimum `compilerOptions` for standalone TS projects (`tsconfig.json`):

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "skipLibCheck": true,
    "isolatedModules": true,
    "allowImportingTsExtensions": true,
    "noEmit": true
  }
}
```

For SvelteKit projects extending `$app/tsconfig`, explicitly keep `"strict": true`
in `tsconfig.json`.

### 4. Static Analysis Without Linter Bloat

- Rely on **TypeScript (`tsc` / `svelte-check`) + `knip`** for static checks.
- Do **not** add ESLint, Prettier, or Biome unless the project explicitly
  requires them.
- Standard `knip.json`:

```json
{
  "$schema": "https://unpkg.com/knip@6/schema.json",
  "ignore": ["dist/**"],
  "rules": {
    "types": "off"
  }
}
```

Adjust `ignore` for generated/vendored UI components (e.g.,
`src/lib/components/ui/**` for shadcn-svelte).

### 5. Testing & Coverage (Vitest + `happy-dom` + V8)

Standardize Vitest configuration (in `vitest.config.ts` or the `test` block of
`vite.config.ts`):

```ts
test: {
  fsModuleCache: true,
  environment: 'happy-dom',
  globals: true,
  coverage: {
    provider: 'v8',
    reporter: ['text', 'html'],
    include: ['src/**'],
    exclude: ['src/types.ts', 'src/setupTests.ts', 'src/**/*.test.ts'],
  },
}
```

- Always enable `fsModuleCache: true`.
- When using `@testing-library/svelte`, add `setupFiles: ['./src/setupTests.ts']`
  importing `@testing-library/jest-dom/vitest`.

### 6. `.gitignore` Baseline

Ignore generated and local artifacts:

```gitignore
node_modules/
coverage/
.vitest/
playwright-report/
test-results/
*.log
```

Include `dist/` in `.gitignore` for Go-embedded SPAs (built before `go build`
and inside Docker), and **keep `dist/` tracked** for userscripts that distribute
via raw GitHub URLs (`@updateURL` / `@downloadURL`).

### 7. Standard Scripts (`scripts/build.sh` & `scripts/run_tests.sh`)

Every repository provides the same two entrypoints under `scripts/` (passing
`shellcheck`, starting with `#!/bin/bash` and `set -euo pipefail`):

| Script | Purpose | Standard Flags / Env |
| --- | --- | --- |
| `./scripts/build.sh` | Build deliverables only (UI + binary, or single-file bundle) | `-w\|--watch` (where applicable), `-h\|--help` |
| `./scripts/run_tests.sh` | Full local verification gate (`bun install --frozen-lockfile && bun prune && bun run verify`, plus Go/E2E stages) | `SKIP_E2E=1` (skip slow browser E2E), `-h\|--help` |

Do not put `build.sh` at the repo root or overload `build.sh --verify` to run
tests—keep build and verification cleanly separated under `scripts/`.

### 8. Agent Documentation (`AGENTS.md`)

- Use `AGENTS.md` as the single source of truth at the repo root, with
  relative symlinks `CLAUDE.md -> AGENTS.md` and `GEMINI.md -> AGENTS.md`.
- Always document `./scripts/build.sh`, `./scripts/run_tests.sh`, the Bun
  scripts (`bun run verify`, `bun run check`, `bun run test`, `bun run build`),
  and any archetype-specific gotchas (worktree `dist/` setup, Playwright
  browser path, etc.).

---

## Verification Before Completion

After creating or updating configs, run the full verification gate with ⟨run⟩
and confirm clean output:

```bash
bun install --frozen-lockfile
bun prune
bun run verify
```

Do not claim completion if `typecheck`, `check:unused`, `test`, or `build`
fails or was skipped.
