---
name: bun-ts-standards
description: Bootstrap or audit Bun/TypeScript project standards (package.json scripts, strict tsconfig, Vitest + happy-dom, knip, Docker/CI, and AGENTS.md) across Go-embedded Svelte 5 SPAs and standalone TypeScript userscripts.
---

# Bun & TypeScript Project Standards (Claude Code adapter)

The method is harness-neutral and shared with agy. It lives in `method.md` next
to this file. Read `method.md` in full with the Read tool, then follow it,
applying the bindings below wherever it writes a `⟨verb⟩`.

## Harness mapping

| Verb | Binding |
|---|---|
| `⟨read⟩` | `Read` |
| `⟨write⟩` | `Write` |
| `⟨edit⟩` | `Edit` |
| `⟨run⟩` | `Bash` |
| `⟨ask-user⟩` | `AskUserQuestion` |

## Harness notes

- Archetype reference guides live under `reference/` next to this file
  (`reference/svelte-go-embed.md`, `reference/userscript.md`). Read only the
  one matching the project under audit or bootstrap.
