---
name: agents-md
description: Create or improve a project's AGENTS.md (the rules file coding agents read at the start of every session). Reads the project, interviews the user with a few short questions, then writes a short, structured AGENTS.md for approval. Use when the user asks to create, write, set up, review, tidy or improve AGENTS.md or the project rules.
---

# agents-md: write or improve AGENTS.md

The user decides the rules; you do the writing. Never invent a rule the user did not give or the project does not show.

## 1. Look before you ask

- Read the project: file list, README, main scripts, test files, requirements or package files.
- Work out what you can yourself: language and libraries, how to run it, how to run the tests, where code and tests live.
- If `AGENTS.md` (or `CLAUDE.md`) exists, read it. Note what is missing, vague, repeated or out of date. You are revising it, not starting again: keep every rule the user wrote unless they agree to drop it.

## 2. Interview: one question at a time

Ask only what the project cannot tell you, **one question per message**, and wait for the answer. Offer a suggested answer the user can accept with "yes". Five questions at most; skip any already answered:

1. **Purpose**: "In one sentence, what is this project and who is it for?"
2. **Boundaries**: "What must the agent never do?" (suggest from the project, e.g. never edit the data file, never delete or weaken tests, never commit secrets)
3. **Done**: "When is a change finished?" (suggest: tests pass, new code has tests, README updated if behaviour changes)
4. **Conventions**: "Any rules for names, style or where files go?" (suggest what you saw in the code)
5. **Past mistakes**: "Has the agent done something you never want repeated?"

If the user says "I don't know", use your suggestion and mark it in the summary as a default they can change.
If the user gives their own answer, use theirs: a suggestion they did not accept is not a rule.

## 3. Draft

Write the file in this structure. Short lines, no essays, at most about 25 lines in total. Leave out a section rather than fill it with guesses.

```markdown
# AGENTS.md

## Project
<one sentence: what it is and who it is for>

## Run and test
- Run: `<command>`
- Test: `<command>`

## Conventions
- <one line each>

## Never
- <one line each>

## Done means
- <one line each>
```

Rules for every line:
- Specific and checkable ("Never change daily_sales.csv", not "be careful with data").
- One rule per line, no repeats.
- No secrets, passwords or keys, and no long explanations: those belong in the README.

## 4. Approve, then save

Show the draft. If you revised an existing file, also list in plain English what you added, removed and reworded, and why.
Ask: "Save this as AGENTS.md? Reply yes, or tell me what to change."
Write the file only after the user says yes. Then suggest they commit it: `git add AGENTS.md && git commit -m "Add project rules"`.

Tip for the user: grow the file from evidence. When the agent makes the same mistake twice, run this skill again and add one line.
