# Skills

Agent skills, installed with [`npx skills`](https://github.com/vercel-labs/skills).

- **Layout:** each skill is `skills/<bucket>/<name>/SKILL.md`, with its other files beside it. A bucket is a kind of work, such as `engineering`.
- **Project-agnostic:** a skill names no real project, and none of its paths or commands. Examples use made-up apps.
- **Self-contained:** only the skill's folder is installed, so its files link to nothing outside it.
- **Listed twice:** a skill has a section in the root [README.md](README.md) and a line in its bucket's `README.md`, both linking to its `SKILL.md`.

Before you commit a new or changed skill, install it from this folder into a temporary project, without `-g`:

```sh
npx skills add <path-to-this-repo> --skill <name> -a claude-code --copy -y
```
