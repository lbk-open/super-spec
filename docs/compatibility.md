# Compatibility

SuperSpec follows two open standards instead of shipping one package per agent.
The 20 ss-* directories are Agent Skills, and the package root is an Agent Plugins
1.0.0 package, so an agent supports SuperSpec by supporting either standard.

## Standards

- **Agent Skills** ([specification](https://agentskills.io/specification)): a
  skill is a directory holding `SKILL.md` with `name` and `description`
  frontmatter. The specification does not say where skills live; its
  [client guide](https://agentskills.io/client-implementation/adding-skills-support)
  names `<project>/.agents/skills/` and `~/.agents/skills/` as the cross-client
  locations. Every SuperSpec skill already satisfies the format: `name` equals
  the directory name, only `name` and `description` are used, and descriptions
  stay under 1024 characters.
- **Agent Plugins** ([specification](https://agent-plugins.org/specification)): a
  package is a root [plugin.json](../plugin.json) whose skills are discovered
  from the fixed `skills/` directory. The manifest cannot list or relocate
  components, so it carries metadata only, and clients recognize a package by
  its `$schema` URL.

Agents that predate the standard keep their vendor manifests:
[.claude-plugin](../.claude-plugin/plugin.json),
[.codex-plugin](../.codex-plugin/plugin.json) and the Pi declaration in
[package.json](../package.json) all point at the same `skills/` tree. No
ZCode, MiniMax Code or Antigravity manifest is needed.

## Agent matrix

Skill locations are what each agent's own documentation says it reads. "Basis"
records where each claim comes from: "local runtime" means the path was also
found in an app installed while this was written, and a claim that rests only on
an installed app's bundled documentation says so, because public pages may
differ. Documentation is not proof of discovery: after
[installing](../INSTALL.md), confirm the ss-* skills in the agent's own skill
list, and recheck its documentation after a major upgrade.

| Agent | Skill locations read | Plugin route | Notes | Basis |
| --- | --- | --- | --- | --- |
| Claude Code | Not used here | [.claude-plugin](../.claude-plugin/plugin.json) local marketplace | Whether a root `plugin.json` is read is undocumented; the vendor manifest stays authoritative | Existing channel, unchanged |
| Codex | `.agents/skills/` | [.codex-plugin](../.codex-plugin/plugin.json) marketplace, or the Agent Plugins package | OpenAI documents root `plugin.json` for new packages and keeps `.codex-plugin` as a compatibility fallback | Existing channel for skill locations; [OpenAI docs](https://developers.openai.com/plugins/build/plugins) for the plugin route |
| OpenCode | `.agents/skills/` | None documented here | Use the bundle route | Existing channel, not re-verified |
| Pi | `.pi/skills/`, `~/.pi/agent/skills/` | Pi npm package | `pi install npm:@lbk-open/super-spec` avoids manual copying | Existing channel, unchanged |
| ZCode | `~/.zcode/skills/`, `~/.agents/skills/`, `<repo>/.zcode/skills/`, `<repo>/.agents/skills/` | Reads `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`; a root `plugin.json` is not read | `name` and `description` required, description up to 1024 characters | [Skill](https://zcode.z.ai/en/docs/skill) and [plugin](https://zcode.z.ai/en/docs/plugin) docs, local runtime, live discovery of the installed bundle |
| MiniMax Code | `~/.agents/skills/` (also `~/.claude/skills/`, `~/.codex/skills/`), `<repo>/.agents/skills/` (also `<repo>/.claude/skills/`, `<repo>/.minimax/skills/`); `~/.minimax/skills/` per its bundled skill documentation | Local package at `~/.minimax/plugins/super-spec/`: the installed app's bundled documentation says a valid Agent Plugins root `plugin.json` is selected before `.minimax-plugin`, Claude-compatible and Codex manifests. Marketplace submission instead requires `.minimax-plugin/plugin.json` | One subdirectory per skill; `name` must equal the directory; symlinks rejected inside local packages | [MiniMax README](https://github.com/MiniMax-AI/mcode-stack) for skill roots, [plugin submission](https://code.minimax.io/docs/code/agents/plugin-submission) for marketplace packages, the installed desktop app's bundled documentation and local runtime for local plugins |
| DeepSeek Harness | `<repo>/.dsh/skills/`, `<repo>/.agents/skills/`, `<dshHome>/skills`, `<agentsHome>/skills` | None offered; its plugins are Cordis bundles | One directory level; the catalog description bound defaults to 500 characters (all SuperSpec descriptions are shorter) | [skills.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/skills.md), local runtime |
| Antigravity | `<repo>/.agents/skills/`, `~/.agents/skills/`, `~/.gemini/config/skills/` | `agy plugin install <path>`, or the package in `.agents/plugins/` or `~/.gemini/config/plugins/` | Detects Agent Plugins by `$schema`; one read returns at most 800 lines or 45 KiB; a preloaded body is cut at 24,000 bytes, which `ss-inspect` (25,872 bytes) exceeds, so it loses its tail only if preloaded | [Skills](https://antigravity.google/docs/skills/), [plugins](https://antigravity.google/docs/plugins) and [build](https://antigravity.google/docs/build-plugins) docs; not installed locally |
| VS Code (GitHub Copilot) | Not used here | Agent Plugins package, `/plugin install <source>` | Skills discovered from `skills/` | [Authoring reference](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference); not verified locally |

ZCode, MiniMax Code, DeepSeek Harness and Antigravity were absent from the
[Agent Skills client showcase](https://agentskills.io/clients) when this was
written. Their rows rest on their own documentation, not on the showcase.

## Adding another agent

1. It reads `.agents/skills/`: use the [bundle route](../INSTALL.md), add a row
   and ship no manifest.
2. It loads Agent Plugins packages: point it at the package root, add a row and
   ship no manifest.
3. Neither, and its own plugin route is verified in the installed agent: add the
   vendor manifest to the validator, version alignment, release automation and
   npm allowlist together.

A row records documented locations, never a live discovery result. Keep its
basis current when an agent changes release.
