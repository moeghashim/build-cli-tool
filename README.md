# build-cli-tool

A reusable **template + skill** for building **tenwhy tool CLIs** — contract-conforming
command-line tools that an agent specialist runs. Clone it, or add it as a skill, to start
building a CLI.

## Use it

- **As a skill** — drop this repo into your agent's skills (e.g.
  `~/.claude/skills/build-cli-tool/`); `SKILL.md` makes it discoverable. Then just ask the
  agent to build a tool.
- **By cloning** — `git clone https://github.com/moeghashim/build-cli-tool` and follow
  `BUILD-A-TOOL.md`.

## What's inside

| File | What it is |
|---|---|
| `BUILD-A-TOOL.md` | The per-tool brief — fill in the block, hand to an agent, get a conforming CLI. |
| `BUILD-THE-KIT.md` | Build the prerequisite, `@tenwhy/agent-cli-kit` (the shared runtime). Do this first. |
| `CONTRACT.md` | The rules every CLI conforms to. *(Synced copy — canonical at <https://tenwhy.pages.dev/CONTRACT.md>.)* |
| `SKILL.md` | Makes this repo installable as an agent skill. |

## The order

```
BUILD-THE-KIT.md  →  build @tenwhy/agent-cli-kit   (once — the prerequisite)
        ↓
BUILD-A-TOOL.md   →  build any tool on the kit      (fill-in, per tool)
```

Both grounded in `CONTRACT.md` (the rules) + the how-to guide at
<https://tenwhy.pages.dev/tool>.

> Canonical home for the contract + how-to is the tenwhy docs
> (<https://tenwhy.pages.dev>). This repo is the distributable template/skill — update it
> when the contract changes.
