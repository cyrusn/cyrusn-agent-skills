---
name: repo-update
description: Update the cyrusn-agent-skills repo by checking what changed, updating README.md, then running git add, git commit, and git push, asking for confirmation at each step. Use when the user asks to update, sync, or push this skills repo.
---

# Repo Update

## Steps
1. Check the repo state with `git status -sb`, `git branch -vv`, and `git fetch origin`. Report local changes, incoming commits (`HEAD..origin/main`), and outgoing commits (`origin/main..HEAD`). If the branch is behind origin, ask before running `git pull`.
2. Review what is new. Run `git status --short` and `git diff` for changed tracked files. For new skill folders, read each `SKILL.md` frontmatter. Summarize the changes in a short list.
3. Update `README.md`. Make sure the Skills table and the Repository Layout tree match the skill folders, using each `SKILL.md` `name` and `description`. Show the proposed changes and ask for confirmation before writing the file.
4. Stage files. List the files to add and ask for confirmation. Then run `git add` with explicit file paths.
5. Commit. Propose a commit message in the form `feat: ...`, `docs: ...`, or `fix: ...`, and ask the user to confirm or edit it. Then run `git commit -m "<message>"`.
6. Push. Show the branch and remote (`origin`) and ask for confirmation. Then run `git push origin <branch>`.
7. Report the final commit hash and the push result.

## Rules
- Ask for confirmation before every write action: editing README, `git pull`, `git add`, `git commit`, and `git push`.
- Use `git add` with explicit paths. Do not use `git add -A` or `git add .` unless the user approves the full list.
- Never run `git push --force`, `git reset --hard`, or `git clean` without explicit approval.
- Stop and report if the push is rejected. Do not try to work around it.
- Before staging, check for secrets or sensitive data, such as passwords, API keys, student data, internal URLs, or personal file paths. Follow the "Before Sharing" section in `README.md`.
- If the working tree has unexpected files, such as `.env` or large binaries, stop and ask.

## Output Format
- Status summary: branch, local changes, incoming and outgoing commits.
- For each step: what will happen, then one confirmation question.
- Final result: commit hash, branch, and push status.
