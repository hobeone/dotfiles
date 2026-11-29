# Archetype Reference: Go-Embedded Svelte 5 SPA

Use alongside `method.md` when the Bun/TypeScript app is a Svelte 5 SPA
embedded into a Go binary via `//go:embed` (e.g., `ui/` or `frontend/`).

---

## Directory & Embed Contract

- Place the SPA in `ui/` (preferred) or `frontend/`.
- Embed the static build output with `//go:embed all:dist` (prefer `all:dist`
  over `dist/*` so dotfiles and nested `_app/` assets are included):

```go
package ui

import "embed"

// DistFS holds the Vite build output (ui/dist/) embedded at compile time.
// Run "cd ui && bun run build" before "go build" to populate dist/.
//
//go:embed all:dist
var DistFS embed.FS
```

- Keep `dist/` gitignored; always build the UI before `go build` or `go test`
  packages that import the embedded FS.

---

## Svelte 5 + Vite + SvelteKit Conventions

- Enforce Svelte 5 runes mode in project files (excluding `node_modules`):

```ts
sveltekit({
  compilerOptions: {
    runes: ({ filename }) =>
      filename.split(/[/\\]/).includes('node_modules') ? undefined : true,
  },
  adapter: adapter({ pages: 'dist', assets: 'dist', fallback: 'index.html' }),
  prerender: { entries: [] },
})
```

- Set `resolve: { conditions: ['browser', 'development'] }` in `vite.config.ts`
  so Svelte 5 component tests resolve browser exports under Vitest + `happy-dom`.
- Proxy `/api` to the local Go server in `server.proxy` for `bun run dev`.
- Add `"prepare": "svelte-kit sync || echo ''"` in `package.json` when using
  SvelteKit so `.svelte-kit/` types stay generated after `bun install`.
- In `src/setupTests.ts`, import `@testing-library/jest-dom/vitest`. If testing
  native `<dialog>` modals under `happy-dom`, stub
  `HTMLDialogElement.prototype.showModal` and `.close` (setting `this.open` and
  dispatching `new Event('close')`).

---

## Docker Multi-Stage Build

Always run the Bun stage natively on `$BUILDPLATFORM` so multi-arch builds
never run Bun/Vite under QEMU emulation. Copy `package.json` and `bun.lock`
before source files for layer caching:

```dockerfile
FROM --platform=$BUILDPLATFORM oven/bun:alpine AS ui-builder
WORKDIR /src/ui
COPY ui/package.json ui/bun.lock ./
RUN bun install --frozen-lockfile
COPY ui/ .
RUN bun run build
```

Then copy `/src/ui/dist` into the Go builder stage before `go build`.

---

## GitHub Actions CI

Run UI checks and build **before** Go tests so `//go:embed` has fresh assets:

```yaml
- name: Set up Bun
  uses: oven-sh/setup-bun@v2
  with:
    bun-version: latest

- name: Install UI dependencies
  working-directory: ui
  run: bun install --frozen-lockfile

- name: Check UI (typecheck + knip)
  working-directory: ui
  run: bun run check

- name: Build UI
  working-directory: ui
  run: bun run build

- name: Run UI tests
  working-directory: ui
  run: bun run test
```

---

## Renovate Rule for `svelte-check`

When using `svelte-check`, cap `typescript` below v7 in `renovate.json` until
`svelte-check` supports the TS 7 compiler API:

```json
{
  "description": "Ignore typescript v7+ upgrades due to missing compiler API in v7.0",
  "matchPackageNames": ["typescript"],
  "allowedVersions": "< 7.0.0"
}
```

---

## Git Worktree Hygiene

- A fresh worktree lacks gitignored `ui/dist/`, causing `//go:embed all:dist`
  to fail. Either run `cd ui && bun install --frozen-lockfile && bun run build`
  or copy `ui/dist` from the main checkout.
- **Never symlink `ui/node_modules`** from the main checkout into a worktree:
  `bun install --frozen-lockfile && bun prune` follows the symlink and rewrites
  the main checkout's installed packages.
