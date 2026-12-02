# Agent skills

Skills in the standard [Agent Skills](https://agentskills.io) format (a folder with a `SKILL.md`). They work with OpenCode, Claude Code, GitHub Copilot, Antigravity and other agents that read skills.

| Skill | What it does |
| --- | --- |
| [`agents-md`](skills/agents-md/SKILL.md) | Writes or tidies a project's `AGENTS.md`: reads the project, asks you up to five short questions one at a time, shows a short structured draft, and saves only after you say yes |

## Install

Ask your agent, opened in your project folder:

```text
Install the agents-md skill in this project. First run `node --version`. If Node.js is missing, stop and tell me how to install it; don't install it yourself. Otherwise run `npx -y skills add zzwwbs/skills --skill agents-md -a opencode -y`, then show me .agents/skills/agents-md/SKILL.md and commit the new files.
```

Or run it yourself (needs Node.js):

```bash
npx -y skills add zzwwbs/skills --skill agents-md -a opencode -y
```

`-a opencode` puts the skill in `.agents/skills/`, which OpenCode, Copilot and Antigravity read; use `-a claude-code` for Claude Code. The `-y` flags skip the questions, which an agent can't answer.

Or copy `skills/agents-md/` into your project's skills folder:

| Agent | Folder |
| --- | --- |
| OpenCode, Antigravity | `.agents/skills/` |
| Claude Code | `.claude/skills/` |
| GitHub Copilot (VS Code) | `.github/skills/` |

## Use

Ask for it by name, no slash needed:

```text
Use the agents-md skill to create our AGENTS.md.
Use the agents-md skill to improve our AGENTS.md.
```

Read `SKILL.md` before you install any skill: it is instructions your agent will follow.
