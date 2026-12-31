---
description: Checks to run before you commit a new or changed skill
---

# Validation

Install the skill from your copy of this repo into a temporary project:

```sh
cd "$(mktemp -d)"
npx skills add <path-to-this-repo> --skill <name> -a claude-code --copy -y
```

Leave out `-g`, which installs the skill for all your projects. Uncommitted changes are installed too.

Then check that:

- `.claude/skills/<name>` has every file of the skill.
- The links in those files work from there.
