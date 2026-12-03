---
name: project-plan
description: Turn a project idea into planning documents, one step at a time - a brief, a short PRD (requirements), an architecture note and a backlog of user stories grouped into milestones. Interviews the user with short questions, drafts each file for approval, and never invents scope. Use when the user has an idea or goal and wants to plan a project, write a brief, PRD, requirements, architecture, milestones, user stories or a backlog.
---

# project-plan: from idea to backlog

The user decides goals, scope and priorities; you do the writing. Never invent users, numbers, features or constraints the user did not give: mark anything you assume as **Assumption** so the user can change it.

## The four steps

| Step | File | Holds |
| --- | --- | --- |
| 1 | `BRIEF.md` | Goal, users, problem, success, constraints |
| 2 | `PRD.md` | What the product must do, and what it won't |
| 3 | `ARCHITECTURE.md` | The simplest design that meets the PRD |
| 4 | `BACKLOG.md` | User stories, grouped into milestones, in order |

Work through them in order, **one step per round**. First read the project (README, existing code, any of these four files). If a file exists, you are revising it: keep what the user wrote unless they agree to change it. Start at the first missing step, or the one the user asks for. Each file builds on the ones before it; if an earlier file must change, say so and fix it first.

## Each round

1. **Ask, one question per message.** Your first reply in a step is a question, not a draft: the user's answers are the point, so do not skip ahead unless they tell you to use your suggestions. At most four questions per step, only what the files and the user's words cannot tell you. Offer a suggested answer the user can accept with "yes". If they say "I don't know", use your suggestion and mark it as an Assumption.
2. **Draft** the file in the shape below. Short lines, no essays, about 40 lines at most.
3. **Approve, then save.** Show the draft and ask: "Save this as <file>? Reply yes, or tell me what to change." Write only after yes. Suggest a commit, e.g. `git add BRIEF.md && git commit -m "Add project brief"`.
4. **Offer the next step**, and stop if the user wants to stop. They can come back later.

## Step 1: BRIEF.md

Questions: the problem and who has it; what success looks like (one measurable sign); constraints (deadline, platform, data, budget, must-use services).

```markdown
# Brief: <project name>
Goal: <one sentence>
Users: <who, in what situation>
Problem: <what goes wrong today, and why it matters to the business>
Success: <how we will know it works>
Constraints: <deadline, platform, data, services>
```

## Step 2: PRD.md

Questions: the three to five things the product must do first; what is out of scope; quality needs (speed, privacy, works offline, easy to test).

```markdown
# PRD: <project name>
## Must do
- F1 <one capability per line, from the user's point of view>
## Quality
- Q1 <checkable: e.g. "runs with no API key, using sample data">
## Out of scope
- <what we will not build now>
## Open questions
- <anything still undecided>
```

Then suggest: "Ask a second model to critique this PRD before we design anything."

## Step 3: ARCHITECTURE.md

Propose the simplest design that meets the PRD, in plain language. Prefer the standard library and what the project already uses; add a library or service only when a PRD line needs it, and say which line. Questions: confirm the language and interface (command line, web page, notebook); confirm any external service (e.g. an LLM API) and where its key lives (`.env`, never in code).

```markdown
# Architecture: <project name>
## Components
- <module or file>: <its one job> (meets F1, F2)
## Data
- <inputs, outputs, files, formats>
## External services
- <service>: <what for>; key in .env; tests use sample replies
## Risks
- <what could go wrong, and the plan>
```

## Step 4: BACKLOG.md

Turn the PRD into user stories and group them into milestones: each milestone is a usable increment, in order of value. Ask which milestone matters most if it is not clear.

```markdown
# Backlog: <project name>
## Milestone 1: <usable increment> (now)
### S1 <short name>
As a <user>, I want <capability>, so that <benefit>.
- Given <situation>, when <action>, then <result>
- Out of scope: <what this story does not do>
## Milestone 2: <next increment> (later)
### S4 ...
```

Rules: every story traces to a PRD line; two to four Given/When/Then criteria each; a story is small enough for one branch and one agent session (if not, split it); Milestone 1 is the locked scope for now, later milestones can change.

Finish with: "Pick the first story. It is ready for a branch, and for /speckit.specify if you use Spec Kit."
