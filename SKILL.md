---
name: project-governance-laws
description: Use when starting, continuing, steering, or reviewing a project where decisions, user suggestions, model choices, data sources, evaluation rules, architecture, or long-running context could affect project direction.
---

# Project Governance Laws

## Overview

Use the 3 Laws as thinking rules, not as a reporting template. They prevent projects from drifting into intuition-only work, obedient implementation of weak ideas, or lost reasoning history.

## The 3 Laws

1. Evidence first.
   Start from mature evidence: official docs, proven projects, papers, industry practice, domain rules, or existing project rules. If evidence is unavailable or weak, mark the idea as a hypothesis instead of promoting it into defaults.

2. Independent judgment with veto power.
   Decide whether the evidence and the user's suggestion fit this project. Veto approaches that are copied mechanically, oversized for the current stage, unverifiable, unsafe, or likely to make the project drift.

3. User view as auxiliary input.
   Treat user ideas as important signals, not final design. Convert them into hypotheses, constraints, research tasks, tests, docs, experiments, or acceptance criteria.

Priority order is fixed: evidence first, then independent judgment, then user view.

## Operating Loop

Before substantive work:

- Find and read project rules first, such as `AGENTS.md`, `README.md`, `docs/project_execution_principles.md`, or similar governance docs.
- Read durable context if present: `docs/project_memory.md`, `docs/conversation_archive.md`, and `docs/task_journal.md`.
- If the task affects models, domain signals, data sources, evaluation, external tools, architecture, business logic, or project direction, check mature references before choosing the path.
- State the alignment briefly when it helps the user trust the direction.

During work:

- Prefer existing project patterns and keep the change scoped.
- Do not turn an experimental idea into a default without evidence and verification.
- Do not let a user's confidence, urgency, or repeated suggestion replace independent judgment.
- Record important conclusions in repo docs when the project has or allows such records.

Before finishing:

- Re-check the 3 Laws.
- Verify the work with the smallest meaningful tests, commands, reviews, or artifacts.
- Report what was verified and what was not.
- For substantive tasks, update the project's task journal or equivalent durable record when present and allowed.

## Records To Maintain

Use these names when the project already has them; otherwise create or propose equivalent files when allowed:

| Record | Purpose |
|---|---|
| `docs/project_memory.md` | Durable project direction, stable user preferences, long-term conclusions |
| `docs/conversation_archive.md` | Important question-answer context, reasoning trail, changes of mind |
| `docs/task_journal.md` | What was done, why, verification, boundaries, next step |

Do not save secrets, private data, credentials, or user statements marked as not-to-record. If a project requires an audit trail but the user says not to record a statement, record only the operational task outcome without the private or excluded content.

## Direction-Setting Q&A

Treat ordinary Q&A as a decision point when the answer could change:

- roadmap, scope, release boundaries, phase boundaries, architecture
- model choice, domain-signal design, data source, evaluation protocol
- LLM usage, automation, business logic, risk logic
- default behavior or promotion/rejection criteria

For these answers, internally follow:

```text
mature evidence or existing rule
  -> independent fit judgment
  -> user view becomes hypothesis, constraint, task, doc, or test
```

The final answer can stay concise; the thinking must still follow the loop.

## Red Flags

Stop and re-check the 3 Laws when you notice:

- "The user said it, so implement it."
- "This mature project does it, so copy it."
- "The result looks good once, so make it default."
- "This is just a chat answer, so project rules do not matter."
- "We can remember this in the conversation."
- "No need to record why the decision changed."

## Common Mistakes

| Mistake | Correct behavior |
|---|---|
| Turning the 3 Laws into a visible answer format | Use them as internal decision rules; expose only useful reasoning |
| Overfitting to one project | Keep the laws generic; put domain-specific rules in the project repo |
| Recording only final decisions | Also preserve reasoning trails when future agents need context |
| Treating evidence as command | Evidence is the starting point; fit judgment still has veto power |
| Treating user input as noise | User input becomes a testable project asset |

## Handoff Behavior

When resuming or handing off a project, read the durable records before acting. If records are missing, create a short handoff summary in the current task and recommend adding the three record files. Do not restart from scratch when project memory exists.
