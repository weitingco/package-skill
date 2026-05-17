# package-skill

Package a local Claude Code skill from `~/.claude/skills/` into a publishable GitHub plugin repo.

---

## Install

```bash
claude plugin marketplace add weitingco/package-skill && claude plugin install package-skill@package-skill
```

---

## Usage

```
/package-skill
```

Claude will ask for the skill name, your GitHub username, output directory, and author name — then read the skill's `SKILL.md` frontmatter, copy all files into the correct plugin structure, write `plugin.json`, `README.md`, and `LICENSE`, init a git repo, and print the exact commands to push to GitHub and share the install one-liner.

Also handles **updating** an existing package: if the output directory already has a git repo, it syncs changes and bumps the patch version.

---

## What gets generated

```
<skill-name>/
├── .claude-plugin/
│   └── plugin.json       ← manifest (name, version, author, keywords)
├── skills/
│   └── <skill-name>/
│       └── <all files from ~/.claude/skills/<skill-name>/>
├── README.md
└── LICENSE
```

Anyone installs the result with:
```bash
claude plugin marketplace add <github-username>/<skill-name> && claude plugin install <skill-name>@<skill-name>
```

---

## License

MIT
