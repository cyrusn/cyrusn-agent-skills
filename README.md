# cyrusn-agent-skills

Personal agent skills for AI coding and writing tools (Raycast AI, Claude Code, Codex, and similar tools that read `SKILL.md` files).

## Skills

| Skill | Description |
|:---|:---|
| [apps-script-otp-webapp](./apps-script-otp-webapp/SKILL.md) | Build a Google Apps Script web app with OTP login, a session token in PropertiesService, Google Sheets storage, and a Tailwind CSS and Alpine.js frontend. |
| [writing-coach](./writing-coach/SKILL.md) | Refine, correct, and polish English or Chinese writing, with corrections and simpler wording. |
| [skill-writer](./skill-writer/SKILL.md) | Help design a short, single-purpose agent skill by interviewing the user, then draft a concise `SKILL.md`. |
| [repo-update](./repo-update/SKILL.md) | Update this repo by checking what changed, updating README.md, then running git add, git commit, and git push, asking for confirmation at each step. |

## Repository Layout

```
cyrusn-agent-skills/
├── README.md
├── apps-script-otp-webapp/
│   └── SKILL.md
├── repo-update/
│   └── SKILL.md
├── skill-writer/
│   └── SKILL.md
└── writing-coach/
    └── SKILL.md
```

Each folder contains one skill. The folder name matches the `name` field in its `SKILL.md`.

## Installation

Clone the repo, then copy the skill folders you want into your skills directory.

```bash
git clone git@github.com:<your-username>/cyrusn-agent-skills.git
mkdir -p ~/.config/agents/skills
cp -r cyrusn-agent-skills/apps-script-otp-webapp ~/.config/agents/skills/
cp -r cyrusn-agent-skills/skill-writer ~/.config/agents/skills/
cp -r cyrusn-agent-skills/writing-coach ~/.config/agents/skills/
```

To update later:

```bash
cd cyrusn-agent-skills
git pull
```

Then copy the updated folders again, as above.

## Creating a New Skill

1. Create a folder with a lowercase, hyphenated name, for example `my-new-skill/`.
2. Add a `SKILL.md` file with this frontmatter:

```markdown
---
name: my-new-skill
description: One or two sentences saying what the skill does and when to use it.
---

# My New Skill

## Steps
1. ...

## Rules
- ...

## Output Format
- ...
```

3. Keep the skill short and focused on one task.
4. Add the skill to the table above.

## Before Sharing

* Do not include passwords, API keys, student data, or internal URLs.
* Replace personal file paths with general ones.

## License

Personal use. Share freely within your team; check the license before reusing publicly.
