---
name: bun-ts-standards
description: Bootstrap or audit Bun/TypeScript project standards (package.json scripts, strict tsconfig, Vitest + happy-dom, knip, Docker/CI, and AGENTS.md) across Go-embedded Svelte 5 SPAs and standalone TypeScript userscripts.
---

# Bun & TypeScript Project Standards (agy adapter)

The method is harness-neutral and shared with Claude Code. It lives in
`method.md` next to this file. Read `method.md` in full with `read_file`, then
follow it, applying the bindings below wherever it writes a `⟨verb⟩`.

## Harness mapping

| Verb | Binding |
|---|---|
| `⟨read⟩` | `read_file` |
| `⟨write⟩` | `write_file` |
| `⟨edit⟩` | `edit_file` |
| `⟨run⟩` | `run_command` |
| `⟨ask-user⟩` | `ask_question` |

## Harness notes

- Archetype reference guides live under `reference/` next to this file
  (`reference/svelte-go-embed.md`, `reference/userscript.md`). Read only the
  one matching the project under audit or bootstrap.
