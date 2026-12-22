# Agent integration

No hosting platform, model, framework, programming language, MCP server or installer is required to read this catalog. Follow the documentation of your actual agent host for installation and activation.

## Discover before starting work

Give your agent the repository URL and ask it to inspect the project and identify relevant skills before implementation. It can read [skills.json](skills.json) and [metrics.json](metrics.json) directly, or use the provided [discover-agent-skills](skills/discover-agent-skills/SKILL.md) skill.

Machine-readable entry points:

- https://raw.githubusercontent.com/MertGedik35/awesome-agent-skills/main/skills.json
- https://raw.githubusercontent.com/MertGedik35/awesome-agent-skills/main/metrics.json

The manifest has a stable qualified ID, a category and an upstream directory. A repository can contain many unrelated skills; do not install the entire collection just because one skill is relevant.

## Install only after selection

1. Read the exact upstream file and the publisher's installation guidance. Confirm that the skill fits the agent host, project, approved tools, runtime and user requirements.
2. Inspect references, scripts, dependencies, external endpoints, license and requested permissions. The manifest blob SHA in our index records what was observed, not an immutable package or a security guarantee.
3. Resolve the upstream Git ref to a full commit and use that commit where the native host supports pinning. Acquire the complete intended skill directory (not simply one copied markdown file), maintaining its relative files and license.
4. Prefer the host's documented project-local installation mechanism. If the host supports the [skills CLI](https://github.com/vercel-labs/skills), it is an optional alternative. Example syntax, not a required tool:

```bash
npx skills add https://github.com/OWNER/REPO/tree/COMMIT/PATH --skill SKILL_NAME
```

Replace the placeholders with verified values and select the intended project-local agent in the installer. Review the installer itself and pin a trusted CLI release rather than executing an arbitrary downloaded version. The example is illustrative, not a tested installation command. Do not execute the placeholder command or globally install by default. A native loader/API or reviewed manual copy from the exact checkout can be used instead. If the source layout requires a vendor plugin, follow the original publisher's instructions and check its additional permissions before installation.

5. Do not overwrite user files, edit global configuration, install unrelated dependencies, enable hooks, run third-party scripts or send data externally without the necessary user authorization.
6. Record the qualified ID, resolved commit, installed path and reviewed permissions in the project's chosen tracking mechanism. Prefer a lockfile if supported.
7. Refresh the skill inventory or restart the agent if its documented workflow requires it. Invoke the skill only when relevant and verify outputs through normal project checks.

When no installer is available or an installation cannot be authorized, present the exact upstream links and use the index only for discovery. Do not pretend a skill is active.

## Optional offline query utility

Clone the catalog, then run `python scripts/catalog.py search --help` with Python 3.10+. It reads local JSON and does not install anything or execute upstream skills. JSON output carries the entry and its separate adoption observations. You may implement your own reader with any language.

## Compare a shortlist and inspect the recorded revision

```bash
python scripts/catalog.py search --query "go concurrency" --category languages --json
python scripts/catalog.py compare mattpocock/skills@code-review getsentry/skills@code-review
```

The comparison returns structured evidence and flags duplicate IDs, same-name installation collisions, overlapping categories, and archived sources. These are review prompts, not a claim that different names cannot conflict. Check the host's existing skill inventory, instruction priority, capability overlap, permissions and dependencies before enabling anything. A category can contain complementary skills.

Each entry now records a verified upstream commit SHA in addition to its manifest blob SHA. Compare links to the observed revision for reference; verify the entire selected directory, including symlinks and nested files, before copying or enabling it. A pinned manifest alone cannot attest to the remaining files. Re-check the current source when new versions are needed.

A skill can be copied into a temporary project-local staging directory for inspection, preserving its files and license without executing it. Never treat staging as activation. Host-specific locations and installation syntax depend on the actual agent; where a project-local supported directory does not exist, simply retain the verified source links.

See [validation scope](VALIDATION.md) for what has and has not actually been tested.

### Host documentation (examples, not required dependencies)

| Agent host | Example project-local location | Reference |
| --- | --- | --- |
| Codex | `.agents/skills/` | [Skill authoring](https://developers.openai.com/codex/skills) |
| Claude Code | `.claude/skills/` | [Skills](https://code.claude.com/docs/en/skills) |
| GitHub Copilot in VS Code | `.github/skills/` | [Agent Skills reference](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) |
| Grok Build Agents Window | `.agents/skills/` or `.cursor/skills/` | [Agent skills](https://docs.grok.com/build/agents-window/skills) |
| Grok Build Terminal UI | `.grok/skills/` | [Skills, plugins and marketplaces](https://docs.grok.com/build/features/skills-plugins-marketplaces) |
| Grok Bot | Bot skill library, not a project folder | [Skills and routines](https://docs.grok.com/grok-bot/skills-routines-and-automations) |
| Grok apps | No documented skill directory | [Welcome to Grok](https://docs.grok.com/grok/overview) |

Check the actual host version, supported directory and precedence rules before copying anything. Other hosts may choose different locations or require plugin packaging. No host is required for using the catalog.

## Grok, Grok Build and Grok Bot

Use one reviewed skill directory and the same discovery workflow on every Grok surface. Do not install the whole catalog, and do not treat a listing as permission to run upstream scripts.

This repository publishes only its own discovery skill into the project folders Grok Build scans:

- `.agents/skills/discover-agent-skills/` and `.cursor/skills/discover-agent-skills/` for the Agents Window, including Cloud Agents that read project skills
- `.grok/skills/discover-agent-skills/` for the Terminal UI

Those copies, plus the Grok Bot and Grok packs under `hosts/`, are generated from [skills/discover-agent-skills/SKILL.md](skills/discover-agent-skills/SKILL.md). `python scripts/catalog.py generate` refreshes them; `python scripts/catalog.py check` fails if they drift.

To install a reviewed catalog skill into Grok Build, use the host skill directories above, or the optional skills CLI with `--agent grok` for Grok Build and `--agent cursor` when the Agents Window is the target. Install one selected skill at a time. Do not install the whole catalog.

User-level `~/.agents/skills/` is the directory both Grok Build surfaces document as shared. Use it only when the user asked for a global install. Cloud Agents do not automatically receive unsynced `~/.agents/skills/` files; project copies remain the reliable path for repository work.

To import this repository into Grok Build from GitHub, use the plugin manifests in `.cursor-plugin/` or the root Agent Plugins `plugin.json`. The plugin contains only the discovery skill. Catalog entries still point at original publishers.

Grok Bot keeps skills in a private library shared by the user's Bots. After review, ask the Bot to save [hosts/grok-bot/discover-agent-skills/SKILL.md](hosts/grok-bot/discover-agent-skills/SKILL.md) under the same name and description. Enable it under **Connect apps** if a Bot cannot see a private skill. A Bot can also read `SKILL.md` from its computer; reading a file is not the same as saving it to the library. This repository cannot write a user's Bot library.

Grok on the web and mobile apps documents chat, files and connectors. Those docs do not describe an Agent Skills loader. Give Grok [hosts/grok/discover-agent-skills/SKILL.md](hosts/grok/discover-agent-skills/SKILL.md) or the catalog links, then follow the same review steps. Do not report a skill as installed on Grok apps.

When the same task may run on more than one of these hosts, keep the skill name, description and body identical, install only into destinations the user approved, and report any host where activation could not be verified.
