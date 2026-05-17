---
name: package-skill
description: Package a local Claude Code skill from ~/.claude/skills/ into a publishable GitHub plugin repo. Use when user wants to publish, share, package, or wrap a local skill for others to install.
---

# Package a Local Skill

Turns a skill in `~/.claude/skills/<name>/` into a standalone GitHub-installable plugin repo.

**Announce at start:** "Using package-skill to package `<skill-name>` into a publishable plugin."

---

## Before starting — gather these inputs

Ask the user if not already provided:

| Input | Default | Notes |
|---|---|---|
| **Skill name** | (required) | Must match a dir in `~/.claude/skills/` |
| **GitHub username** | (required) | For plugin.json + README install command |
| **Output directory** | `~/Claude/<skill-name>` | Where to create the repo |
| **Author display name** | (ask) | Goes in plugin.json |
| **License** | MIT | MIT unless user says otherwise |

Read the target skill's `SKILL.md` frontmatter to auto-fill `name` and `description` for `plugin.json`.

---

## Steps

### 1. Read the source skill

```bash
cat ~/.claude/skills/<skill-name>/SKILL.md
ls ~/.claude/skills/<skill-name>/
```

Extract from frontmatter: `name`, `description`. List all files to copy.

### 2. Create the plugin directory structure

```bash
mkdir -p <output-dir>/.claude-plugin
mkdir -p <output-dir>/skills/<skill-name>
```

If the skill has supporting files beyond `SKILL.md` (e.g. `HTML_SHELL.md`, `REFERENCE.md`, `scripts/`), create subdirs as needed.

### 3. Write `.claude-plugin/plugin.json`

```json
{
  "name": "<skill-name>",
  "description": "<description from SKILL.md frontmatter>",
  "version": "1.0.0",
  "author": {
    "name": "<author display name>",
    "url": "https://github.com/<github-username>"
  },
  "homepage": "https://github.com/<github-username>/<skill-name>",
  "repository": "https://github.com/<github-username>/<skill-name>",
  "license": "<license>",
  "keywords": []
}
```

Fill `keywords` from skill content (1–5 relevant terms).

### 4. Copy all skill files

```bash
cp -r ~/.claude/skills/<skill-name>/. <output-dir>/skills/<skill-name>/
```

### 5. Write `README.md`

Use this template — fill in all `<placeholders>`:

```markdown
# <skill-name>

<description from SKILL.md>

---

## Install

\```bash
claude plugin marketplace add <github-username>/<skill-name> && claude plugin install <skill-name>@<skill-name>
\```

---

## Usage

\```
/<skill-name>
\```

<2–4 sentences describing what happens when the skill runs — derived from SKILL.md process section>

---

## License

<license>
```

### 6. Write `LICENSE`

Use the standard MIT text with current year and author display name.

### 7. Copy any supporting docs

If the source skill references external docs (guideline files, examples), check if the user wants them included under `docs/`. Ask briefly: "Any extra docs to include?"

### 8. Init git and commit

```bash
cd <output-dir>
git init
git branch -m main
git add .
git commit -m "feat: initial release of <skill-name> skill"
```

### 9. Print next steps

Output exactly this block (filled in):

```
Plugin repo ready at: <output-dir>

To publish:
  cd <output-dir>
  git remote add origin https://github.com/<github-username>/<skill-name>
  git push -u origin main

Others install with:
  claude plugin marketplace add <github-username>/<skill-name> && claude plugin install <skill-name>@<skill-name>
```

---

## Plugin structure reference

```
<skill-name>/
├── .claude-plugin/
│   └── plugin.json       ← manifest (name must match skill dir name)
├── skills/
│   └── <skill-name>/
│       ├── SKILL.md       ← required
│       └── <any other files from local skill>
├── docs/                  ← optional
├── README.md
└── LICENSE
```

**Critical:** the directory name under `skills/` must exactly match the `name` field in `plugin.json` and the dir name in `~/.claude/skills/`. This is how Claude Code resolves `/<skill-name>` to the right `SKILL.md`.

---

## Updating an existing package

If `<output-dir>` already exists and has a git repo:
1. `cp -r ~/.claude/skills/<skill-name>/. <output-dir>/skills/<skill-name>/`
2. Update `version` in `plugin.json` (bump patch unless breaking change)
3. `git add . && git commit -m "chore: sync skill updates"`
4. Remind user to `git push` and create a GitHub release if desired
