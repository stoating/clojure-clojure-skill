# Agent instructions

This repository contains the **`clojure`** skill — a structured set of Markdown files that teach an AI coding agent how to write and review idiomatic Clojure code following the community Clojure Style Guide.

**Any agent that understands this `AGENTS.md` convention should:**

1. Treat `clojure/SKILL.md` as the entry point — it contains a decision table pointing to the right reference file for the task.
2. Load reference files on demand based on that table:
   - `source-layout.md` — line length, indentation, alignment, blank lines, brackets, `ns` form structure, namespace naming and aliases
   - `naming.md` — functions/vars (lisp-case), protocols/records (PascalCase), predicates (`?`), unsafe fns (`!`), dynamic vars (`*earmuffs*`), constants, unused bindings, idiomatic param names
   - `idioms.md` — threading macros, `when`/`if`, `if-let`/`when-let`, `cond`/`condp`/`case`, sets as predicates, Java interop, data structures, mutation (refs/agents/atoms), strings, math, exceptions
   - `functions-macros.md` — function length, arity ordering, positional params, pre/post conditions, higher-order fns, macros (function-first, usage-first, break complex macros, syntax-quote)
   - `documentation.md` — comment syntax (`;;;;`/`;;;`/`;;`/`;`), `#_`, docstrings, metadata (`:added`, `:deprecated`, `:see-also`, `:no-doc`, `:private`)
   - `testing.md` — test directory layout, namespace naming (`-test` suffix), `deftest` naming, `testing` blocks, `are`, `match?`, `thrown?`
3. Apply style guide rules when writing new Clojure code, reviewing existing code, or answering questions about Clojure conventions.
4. Prefer functional style — use mutation only when it makes sense.

This file follows the [agents.md](https://agents.md/) convention and is honored by OpenAI Codex CLI, Cursor, Aider, Zed, Amp, Gemini CLI, Google Jules, Windsurf, Factory, RooCode, and many others.

For Claude Code, the richer native format is `.claude-plugin/` + `clojure/SKILL.md`.
