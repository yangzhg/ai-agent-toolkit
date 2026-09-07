# AI Agent Toolkit

A personal collection of reusable building blocks for AI agents: skills, prompts, scripts, templates, and other focused tools.

这是一个持续积累的个人 AI Agent 工具仓库，用于沉淀可复用的 Skills、提示词、脚本、模板以及其他小而专注的工具。

## Repository layout

| Path | Contents |
| --- | --- |
| `skills/` | Portable, self-contained agent skills |

New top-level categories will be added only when the first real tool needs them.

## Tool catalog

| Type | Tool | Purpose |
| --- | --- | --- |
| Skill | [`focused-code-work`](skills/focused-code-work/SKILL.md) | Diagnose, implement, refactor, and review bounded code tasks with current evidence and risk-based verification |
| Skill | [`prevent-revision-leakage`](skills/prevent-revision-leakage/SKILL.md) | Keep corrections, rejected alternatives, and obsolete requirements out of final artifacts |

## Using a tool

Each tool directory contains its implementation or instructions and is the source of truth for its behavior. Use the catalog to find a tool, then follow the generic setup below unless that tool declares additional requirements.

### Install a skill

Clone the repository, then copy or link the skill directory into a location your agent tool discovers:

```sh
git clone https://github.com/yangzhg/ai-agent-toolkit.git
cd ai-agent-toolkit

SKILL_NAME="replace-with-skill-directory"
AGENT_SKILLS_DIR="/path/used/by/your-agent-tool"
mkdir -p "$AGENT_SKILLS_DIR"
cp -R "skills/$SKILL_NAME" "$AGENT_SKILLS_DIR/"
```

Each skill uses a self-contained `SKILL.md` with YAML frontmatter and Markdown instructions. No model, vendor, or proprietary runtime is required by the skill itself. Discovery paths, explicit invocation syntax, and automatic selection behavior depend on the agent tool, so use that tool's skill-loading mechanism.

Optional tool-specific files may provide display metadata, default prompts, dependency declarations, or invocation policy for a compatible host. They enhance that integration without replacing or changing the portable behavior defined in `SKILL.md`; tools that do not recognize an adapter can ignore it.

When a tool supports loading skills directly from a repository or project directory, you can point it at `skills/` instead of copying individual directories.

## Adding tools

- Put each tool in a self-contained directory under the appropriate category.
- Keep portable behavior in `SKILL.md`; add tool-specific adapters only when they provide optional integration without changing the core skill.
- Keep instructions concise and place supporting resources next to the tool that uses them.
- Validate executable artifacts and skills before publishing them.
- Add the tool to the catalog above.
- Introduce new repository structure only when a real tool requires it.
