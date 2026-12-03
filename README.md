# Agent skills

Skills in the standard [Agent Skills](https://agentskills.io) format (a folder with a `SKILL.md`). They work with OpenCode, Claude Code, GitHub Copilot, Antigravity and other agents that read skills.

| Skill | What it does |
| --- | --- |
| [`agents-md`](skills/agents-md/SKILL.md) | Writes or tidies a project's `AGENTS.md`: reads the project, asks you up to five short questions one at a time, shows a short structured draft, and saves only after you say yes |
| [`project-plan`](skills/project-plan/SKILL.md) | Turns a project idea into four short planning files, one step at a time: `BRIEF.md`, `PRD.md`, `ARCHITECTURE.md` and `BACKLOG.md` (user stories grouped into milestones). Asks a few questions per step, shows each draft, and saves only after you say yes |

## Install agents-md

Installing gives you one folder, `agents-md`, holding one file, `SKILL.md`. Where the folder goes depends on your agent:

| Agent | Project folder | Every project (global) |
| --- | --- | --- |
| OpenCode, GitHub Copilot, Antigravity | `.agents/skills/agents-md/` | `~/.agents/skills/agents-md/` |
| Claude Code | `.claude/skills/agents-md/` | `~/.claude/skills/agents-md/` |

Install it in the project folder unless you want it everywhere. A project install travels with the project, so anyone who opens it gets the same skill. One folder is enough: OpenCode, Copilot and Antigravity all read `.agents/skills/`.

Pick one of three ways. They end in the same place.

### A. Ask your agent

Open your agent in the project folder and paste:

```text
Install the agents-md skill from github.com/zzwwbs/skills into this project, in one folder only. If Node.js is installed (check with `node --version`), run `npx -y skills add zzwwbs/skills --skill agents-md -a opencode -y`. If not, download skills/agents-md/SKILL.md from that repo into .agents/skills/agents-md/SKILL.md. Then show me the file. If this folder is a git repo, commit the new files.
```

### B. Run the command yourself (needs Node.js)

```bash
npx -y skills add zzwwbs/skills --skill agents-md -a opencode -y
```

The `-y` flags skip its questions. This route also writes `skills-lock.json`, so `npx skills update` can fetch a newer version later.

### C. Copy it by hand (no Node.js needed)

1. In your project, make the folders `.agents/skills/agents-md/`.
2. Open [SKILL.md on GitHub](https://github.com/zzwwbs/skills/blob/main/skills/agents-md/SKILL.md), click **Download raw file**, and save it in that folder as `SKILL.md`.

### Claude Code, or every project

- **Claude Code:** in A or B, change `-a opencode` to `-a claude-code`. In A or C, change `.agents` to `.claude`.
- **Every project:** in A or B, add `-g` to the command. In C, use the folder in your home directory shown in the table.

### Check it worked

- The folder is there and holds `SKILL.md`. Folders starting with a dot may be hidden in Finder or File Explorer; VS Code shows them.
- Start a new agent session (most agents only look for skills at the start) and ask: "What skills do you have?"
- Read `SKILL.md`. It is instructions your agent will follow, so check what it asks the agent to do.

## Install project-plan

The same three ways as agents-md: in each command, prompt and folder above, change `agents-md` to `project-plan`. For example:

```bash
npx -y skills add zzwwbs/skills --skill project-plan -a opencode -y
```

## Use

Ask for it by name, no slash needed:

```text
Use the agents-md skill to create our AGENTS.md.
Use the agents-md skill to improve our AGENTS.md.
```

```text
Use the project-plan skill. My idea: <one or two sentences>.
Use the project-plan skill to revise PRD.md.
```
