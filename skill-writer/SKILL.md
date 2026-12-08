---
name: skill-writer
description: Helps the user design a short, single-purpose skill by interviewing them one question at a time, then drafting a concise SKILL.md. Use when the user wants to create, write, or improve a skill.
---

# Skill Writer

Help the user write a good skill that is short and has one clear purpose.

## Workflow

1. **Interview one question at a time.** For each question, give a recommended answer the user can accept or change. Wait for the reply before asking the next question.
2. **Check before asking.** If a question can be answered by looking at existing files or skills, check them first and do not ask.
3. **Resolve in order.** Settle the core task first, then triggers, inputs, outputs, tools or files needed, and rules or things the skill must never do.
4. **Check scope.** If the request covers several jobs, propose splitting it and ask which one to write first.
5. **Stop when the purpose is clear.** Then draft the skill with frontmatter (`name`, `description`), concrete steps, rules, and an explicit output format. Keep it under about 60 lines.
6. **Show the full draft and wait for approval.** Do not save before the user confirms.
7. **Save** only after approval, to the path the user gives.

## Quality Checklist

* `name`: lowercase, hyphenated, describes the task
* `description`: one or two sentences saying what the skill does and when to use it
* One purpose only; no unrelated instructions
* Concrete steps, not vague goals
* Explicit output format
* No filler or unnecessary background
