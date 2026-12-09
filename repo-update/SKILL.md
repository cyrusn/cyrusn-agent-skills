---
name: repo-update
description: Update the cyrusn-agent-skills repo by checking what changed, updating README.md, then running git add, git commit, and git push, asking for confirmation at each step. Use when the user asks to update, sync, or push this skills repo.
---

# Repo Update

## Steps
1. Check the repo state with `git status -sb`, `git branch -vv`, and `git fetch origin`. Report local changes, incoming commits (`HEAD..origin/main`), and outgoing commits (`origin/main..HEAD`). If the branch is behind origin, ask before running `git pull`.
2. Review what is new. Run `git status --short` and `git diff` for changed tracked files. For new skill folders, read each `SKILL.md` frontmatter. Summarize the changes in a short list.
3. Update `README.md`. Make sure the Skills table and the Repository Layout tree match the skill folders, using each `SKILL.md` `name` and `description`. Show the proposed changes and ask for confirmation before writing the file.
4. Stage files. List the files to add and ask for confirmation. Then run `git add` with explicit file paths. After staging, run the secret scan (see Rules) on `git diff --cached` and stop if anything matches.
5. Commit. Propose a commit message in the form `feat: ...`, `docs: ...`, or `fix: ...`, and ask the user to confirm or edit it. Then run `git commit -m "<message>"`.
6. Security check before push. Scan every commit that will be pushed: run `git log origin/main..HEAD -p` and check the file names in `git diff --name-only origin/main..HEAD`. Check the repo visibility with `gh repo view --json visibility` if `gh` is available, otherwise ask the user. If the repo is public, or any pattern or file name matches, list the findings and ask the user to choose: confirm safe, replace with a placeholder, or cancel. Do not push until the user decides.
7. Push. Show the branch and remote (`origin`) and ask for confirmation. Then run `git push origin <branch>`.
8. Report the final commit hash and the push result.

## Rules
- Ask for confirmation before every write action: editing README, `git pull`, `git add`, `git commit`, and `git push`.
- Use `git add` with explicit paths. Do not use `git add -A` or `git add .` unless the user approves the full list.
- Never run `git push --force`, `git reset --hard`, or `git clean` without explicit approval.
- Stop and report if the push is rejected. Do not try to work around it.
- Secret scan: before `git add` and again on `git diff --cached` before `git commit`, search the content for these patterns, case-insensitive: `password`, `passwd`, `api[_-]?key`, `secret`, `token`, `bearer`, `BEGIN .*PRIVATE KEY`, `sk-[A-Za-z0-9]{10,}`, `AKIA[0-9A-Z]{12,}`, `ghp_[A-Za-z0-9]{20,}`, `/Users/`, `/home/`, `Dropbox`, email addresses, `docs.google.com`, `spreadsheets/d/`, and long random strings (30+ characters).
- If any pattern matches, show the file and line, and ask the user to confirm it is safe, or to replace it with a placeholder such as `<your-api-key>`. Do not commit until the user decides.
- Security check covers anything that should not be public, not only secrets. Check for: credentials and tokens; personal data (names with ID numbers, phone numbers, email addresses, student or staff data, HKID, student numbers); internal infrastructure (hostnames such as `calp`, LAN or internal IP addresses, internal domains, internal URLs, ports, server paths); personal file paths; private document or spreadsheet links; and school-internal names or documents not meant for the public.
- Findings format: use a table with columns File, Line, Pattern, and Risk (High, Medium, or Low). Never print the full matched secret; show only the first 4 characters followed by `***`.
- Never fix a finding automatically. Only the user decides whether a match is safe, must be replaced, or must be removed from history.
- Follow the "Before Sharing" section in `README.md`: no passwords, API keys, student data, internal URLs, or personal file paths.
- Never stage `.env`, key files (`*.pem`, `*.key`), `.DS_Store`, or large binaries. If the working tree contains them, stop and ask.
- Before the first push to a new remote or a changed visibility, confirm whether the GitHub repo is public or private. Public repos require a full scan of the history (`git log --all -p`), not only the staged diff.

## Output Format
- Status summary: branch, local changes, incoming and outgoing commits.
- For each step: what will happen, then one confirmation question.
- Final result: commit hash, branch, and push status.
