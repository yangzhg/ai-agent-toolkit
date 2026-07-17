# AI Agent Toolkit

A personal collection of reusable building blocks for AI agents: skills, prompts, scripts, templates, and other focused tools.

这是一个持续积累的个人 AI Agent 工具仓库，用于沉淀可复用的 Skills、提示词、脚本、模板以及其他小而专注的工具。

## Repository layout

| Path | Contents |
| --- | --- |
| `skills/` | Self-contained agent skills and their metadata |

New top-level categories will be added only when the first real tool needs them.

## Tool catalog

| Type | Tool | Purpose |
| --- | --- | --- |
| Skill | [`make-focused-code-changes`](skills/make-focused-code-changes/SKILL.md) | Produce minimal, correct, coherent, and reviewable code changes |

## Using a tool

Each tool directory contains its implementation or instructions and is the source of truth for its behavior. Use the catalog to find a tool, then follow the generic setup below unless that tool declares additional requirements.

### Install a Codex skill

Clone the repository and copy the skill you want into your personal Codex skills directory:

```sh
git clone https://github.com/yangzhg/ai-agent-toolkit.git
cd ai-agent-toolkit

SKILL_NAME="replace-with-skill-directory"
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R "skills/$SKILL_NAME" "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Start a new Codex task after installation. Invoke a skill explicitly with its `$skill-name`, or let Codex select it when the skill description matches the task.

## Adding tools

- Put each tool in a self-contained directory under the appropriate category.
- Keep instructions concise and place supporting resources next to the tool that uses them.
- Validate executable artifacts and skills before publishing them.
- Add the tool to the catalog above.
- Introduce new repository structure only when a real tool requires it.
