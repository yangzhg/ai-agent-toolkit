# AI Agent Toolkit

A growing collection of reusable skills and supporting tools for AI coding agents.

这是一个持续积累的个人 AI Agent 工具仓库，用来保存可复用的 Skills，以及后续可能加入的 prompts、scripts 和 templates。

## Contents

| Path | Purpose |
| --- | --- |
| `skills/` | Reusable agent skills |

### Available skills

- [`make-focused-code-changes`](skills/make-focused-code-changes/SKILL.md) — Make the smallest correct, coherent, and reviewable change in an existing codebase. It emphasizes scope control, repository consistency, compatibility, meaningful tests, and final diff review.

## Install a skill for Codex

Clone the repository, then copy the skill into your personal Codex skills directory:

```sh
git clone https://github.com/yangzhg/ai-agent-toolkit.git
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ai-agent-toolkit/skills/make-focused-code-changes "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Start a new Codex task and invoke it explicitly when needed:

```text
Use $make-focused-code-changes to implement this change.
```

Codex can also invoke the skill automatically when its description matches the task.

## Repository principles

- Keep each tool self-contained and directly useful.
- Prefer concise instructions over duplicated background material.
- Validate skills before publishing them.
- Add structure only when real tools require it.
