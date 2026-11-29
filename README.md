# ClaudeDesigner

A design workflow skill for interface audits, focused refinements and redesigns. Built for people who want a clear, usable product rather than a fixed template.

**Independent community project. Not an Anthropic product; not affiliated with or endorsed by Anthropic.** The project name is pending trademark permission review before public release.

## What it does

- Routes an audit, local improvement or redesign according to the user's request.
- Works from real user tasks, existing interfaces and project constraints.
- Covers professional app layouts, useful copy, meaningful visualizations and interaction states.
- Respects keyboard navigation, accessibility and platform conventions.
- Refers to Anthropic's published design guidance; original snapshots and selected helpers are included as third-party materials.

## Install locally

Requires an agent client that supports the Agent Skills directory format. Select the destination for your client and copy the entire skill folder. These commands refuse to overwrite an existing installation.

**Codex (macOS / Linux):**

```sh
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/claude-designer" && cp -R claude-designer "$HOME/.codex/skills/claude-designer"
```

**Antigravity global skills:**

```sh
mkdir -p "$HOME/.gemini/config/skills"
test ! -e "$HOME/.gemini/config/skills/claude-designer" && cp -R claude-designer "$HOME/.gemini/config/skills/claude-designer"
```

Run commands from the repository root. If the target already exists, review and back it up before replacing it. Skill discovery depends on client version and settings. No automatic client changes are made.

## Usage

Invoke `claude-designer` with a concrete task. Examples:

- “Audit the information hierarchy of this desktop app. Report findings only.”
- “Refine this settings screen while preserving its interactions.”
- “Design a dense reverse-engineering workbench, with a readable function list and inspector.”

For existing products, provide the code, real UI state and constraints. A skill is guidance for an agent, not a design engine or guarantee of visual quality.

## What's included

The primary instructions are in `claude-designer/SKILL.md`. `references/` includes source links and preserved upstream reference snapshots with their licenses. `upstream/` includes selected helper scripts and templates; they are not run automatically and may need additional dependencies. Upstream theme definitions, fonts, the theme showcase PDF and some upstream helpers are not included. The official source links in the skill may need internet access.

The skill has passed a basic structure check. Interactive client discovery and a full design effectiveness evaluation are not yet verified for this release candidate.

## Attribution and license

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the individual upstream license files. The project is distributed under [Apache-2.0](LICENSE); third-party materials retain their own notices and terms.

## Status

Pre-release candidate. Public release and trademark permission review are pending. No claim of affiliation, official status, benchmark superiority or complete coverage of all Anthropic design materials is made.
