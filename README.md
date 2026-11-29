# ClaudeDesigner

**A design workflow skill for interfaces that need to be clear, usable, and considered.**

ClaudeDesigner helps an agent audit, refine, or redesign an interface with the user's task and the existing product as its starting point. It brings together a routing guide, selected Anthropic design references, and practical guidance for professional workspaces.

> **Early preview.** This is an independent community project, not an Anthropic product, and is not affiliated with or endorsed by Anthropic. The project name's trademark permission is under review.

[中文说明](#中文说明) · [Install](#install) · [Usage](#usage) · [Sources & license](#sources--license)

## What it helps with

| Work | How the skill approaches it |
| --- | --- |
| **Audit** | Identify important problems in hierarchy, usability, and interaction; report findings without editing when the request is audit-only. |
| **Refine** | Improve the requested area while preserving the existing design system and working behavior. |
| **Redesign** | Reconsider the layout and interaction around real user tasks, content, and constraints. |
| **Visual work** | Route to the relevant design references and available tools for posters, generative art, web artifacts, and other media. |

The guidance favors meaningful labels, honest states, accessible controls, and appropriate information density. User requirements and project rules take priority over style defaults.

## Install

Clone the repository first:

```sh
git clone https://github.com/unbinlab/ClaudeDesigner.git
cd ClaudeDesigner
```

Copy the skill into **one** of the following locations. The commands stop if a folder with the same name already exists.

**Codex (macOS / Linux)**

```sh
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/claude-designer" &&
  cp -R claude-designer "$HOME/.codex/skills/claude-designer"
```

**Antigravity (global skills)**

```sh
mkdir -p "$HOME/.gemini/config/skills"
test ! -e "$HOME/.gemini/config/skills/claude-designer" &&
  cp -R claude-designer "$HOME/.gemini/config/skills/claude-designer"
```

If the target already exists, review and back it up before replacing it. Discovery depends on the client version and its configuration. Copying the folder has been checked in isolated directories; interactive client discovery has not yet been verified.

## Usage

Ask your agent to use `claude-designer`, and provide the relevant code, screens, and constraints:

> Use ClaudeDesigner to audit this desktop workbench. Focus on information hierarchy, control labels, and keyboard navigation. Report findings before making changes.

Other starting points:

- “Refine this settings screen while preserving its existing interactions.”
- “Redesign this monitor so I can tell whether the agent is working, waiting, or blocked.”
- “Design a poster from this brief, using only the essential text.”

ClaudeDesigner supplies instructions to an agent. It does not include a model, run automatically, or guarantee a particular visual result.

## What's inside

```text
claude-designer/
├── SKILL.md       # Main workflow and reference routing
├── references/    # Design guidance, source links, and upstream licenses
└── upstream/      # Selected upstream templates and helper scripts
```

Selected Anthropic reference snapshots and helpers are included. Helpers are **not** run automatically and may require additional dependencies. Theme definitions, fonts, the theme showcase PDF, and some upstream helpers are not included. See [release notes](RELEASE_NOTES.md) for the verification scope and known limitations.

## Sources & license

- [Third-party notices and pinned upstream versions](THIRD_PARTY_NOTICES.md)
- [Upstream file manifest](UPSTREAM_MANIFEST.json)
- [Apache-2.0 license](LICENSE)

The included upstream files retain their respective license notices. This project does not claim to contain every Anthropic design resource or to outperform other design skills. Client discovery and real-world design effectiveness remain to be validated.

---

## 中文说明

ClaudeDesigner 是一个设计工作流技能，帮助 Agent 根据你的要求进行**界面审计、局部优化或整体重设计**。它关注真实用户任务、信息层级、必要文字、交互状态和专业工具界面的可读性。

使用时，先按上方说明把 `claude-designer` 文件夹复制到对应客户端的技能目录，再在任务中指定使用 ClaudeDesigner。提供现有界面、代码和具体限制，通常能让设计更贴合项目。

本项目为**独立社区项目**，并非 Anthropic 官方产品，也未获其背书。项目名称的商标许可仍在核查中。完整来源与许可见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)；客户端识别与实际设计效果尚未完整验证。
