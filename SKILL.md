---
name: build-cli-tool
description: Build a command-line tool (CLI) for the tenwhy agent workforce — a contract-conforming tool that an agent specialist runs. Use when asked to build or create a CLI, a "tenwhy tool", or a tool like an SEO/research/catalog tool: it scaffolds the tool, implements its commands (read-only pipeline, or plan/apply for mutations), and makes it pass `agent-cli-kit verify`. Also covers building the prerequisite `agent-cli-kit` first if it doesn't exist yet.
---

# Build a tenwhy CLI tool

This skill builds a **tenwhy tool CLI** — the unit of work an agent specialist runs — so it
conforms to the contract (uniformity across tools beats per-tool cleverness, because the
users are agents).

Files in this skill folder:
- **`CONTRACT.md`** — the rules every CLI obeys (the normative spec).
- **`BUILD-A-TOOL.md`** — the per-tool brief: fill in the block, then follow it.
- **`BUILD-THE-KIT.md`** — how to build the prerequisite, `@tenwhy/agent-cli-kit`.

## How to use it

1. **If `@tenwhy/agent-cli-kit` doesn't exist yet, build it first** — follow
   `BUILD-THE-KIT.md`. The kit implements the contract once so every tool stays thin.
2. **To build a tool:** fill in the block at the top of `BUILD-A-TOOL.md`
   (TOOL · SPECIALIST · PURPOSE · KIND · COMMANDS · RESULT SCHEMA · EXTERNAL), then follow
   that brief. Read `CONTRACT.md` for the rules.
3. **Conform, don't drift.** A tool is done when `agent-cli-kit verify` is green and the
   definition-of-done checklist in `BUILD-A-TOOL.md` passes.

The canonical, always-current versions live at <https://tenwhy.pages.dev/tool> and
<https://tenwhy.pages.dev/CONTRACT.md>.
