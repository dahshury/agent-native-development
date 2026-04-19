# agent-native-development

A Claude Code / Codex / Cursor / Gemini / Copilot skill that bundles Factory AI's "agent-native development" trilogy into one file:

1. **Never call `useEffect` directly** — use derived state, event handlers, `useMountEffect`, or a data-fetching library.
2. **Lint-Driven Development (LDD)** — encode architecture as lint rules, not as a style guide nobody re-reads.
3. **Agent Readiness** — treat the codebase itself as the interface AI agents work against.

## Install

```bash
npx skills add dahshury/agent-native-development
```

The skill activates automatically for React component work, side-effect refactors, lint-rule discussions, `AGENTS.md` setup, codebase audits for AI agents, and any mention of the trilogy topics.

## What's in this repo

- [`SKILL.md`](./SKILL.md) — the skill itself. One file, ~350 lines, BAD / GOOD code pairs, decision checklists.
- `LICENSE` — MIT.

## Provenance

This skill consolidates ideas published by **Alvin Sng** and **Factory AI**:

- *Why we banned React's useEffect* — [thread](https://x.com/alvinsng/status/2033969062834045089) and [skill gist](https://gist.github.com/alvinsng/5dd68c6ece355dbdbd65340ec2927b1d)
- *Using Linters to Direct Agents* — [factory.ai/news/using-linters-to-direct-agents](https://factory.ai/news/using-linters-to-direct-agents)
- *Introducing Agent Readiness* — [factory.ai/news/agent-readiness](https://factory.ai/news/agent-readiness)
- Rachel Cantor — *Why Banning useEffect Is Really About Agents* — [rachel.fyi](https://rachel.fyi/posts/why-banning-useeffect-is-really-about-agents)
- [`@factory/eslint-plugin`](https://github.com/Factory-AI/eslint-plugin) (Apache-2.0)
- Alejandro Bailo — [`no-use-effect` reference skill](https://github.com/alejandrobailo/no-use-effect)

Original ideas and code examples belong to their authors. This skill rephrases, re-organizes, and adapts them into a single place so an agent can apply them consistently.

## Using it without the `skills` CLI

Clone (or copy `SKILL.md`) into one of the standard skill locations:

```
.claude/skills/agent-native-development/SKILL.md
.agents/skills/agent-native-development/SKILL.md
skills/agent-native-development/SKILL.md
```

Claude Code, Codex, Cursor, Droid, and Gemini CLI all resolve skills from these paths.

## Contributing

Issues and PRs welcome. Keep the single-file structure; if a section grows past ~80 lines, split it into `references/<topic>.md` and add a pointer from `SKILL.md`.
