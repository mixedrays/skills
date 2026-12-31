# Skills

[![skills.sh](https://skills.sh/b/mixedrays/skills)](https://skills.sh/mixedrays/skills)

Skills for coding agents. They work in any project, and with any agent that [`npx skills`](https://github.com/vercel-labs/skills) supports, including Claude Code, Codex and Cursor.

## Install

```sh
npx skills add mixedrays/skills
```

This adds the skills to the current project. Add `--skill modular-docs` to pick one, or `-g` to install for all your projects.

## Skills

### [modular-docs](skills/engineering/modular-docs/SKILL.md)

Rules for splitting a repo's docs into modules: one-topic Markdown files that link to each other like imports. Each rule is stated once, each folder has an index, and people and agents open only the files a task needs.

Before, two long files repeat each other:

```text
larder/
├── AGENTS.md            # setup, code style, tests, pull requests
└── CONTRIBUTING.md      # the same rules, in other words
```

After, both link to the same modules:

```text
larder/
├── AGENTS.md            # what an agent must always know, and links
├── CONTRIBUTING.md      # a link to the index
└── contributing/
    ├── README.md        # index: every file and its description
    ├── setup.md
    ├── validation.md
    ├── code.md
    ├── comments.md
    ├── pull-requests.md
    └── tests/
        ├── README.md    # index of the tests folder
        ├── unit.md
        └── browser.md
```

The skill includes this `contributing/` folder as [an example](skills/engineering/modular-docs/example/README.md).

To use it, ask your agent for something like "split our contributing docs into modules". The agent also picks it up when it edits docs that already work this way.

### [pr](skills/engineering/pr/SKILL.md)

A template for pull request bodies that are fast to review. It has three parts:

- **Summary:** the smallest diagram, diff sketch or tree that shows the change.
- **Evidence:** what happened before the change, and what happens now.
- **Merge danger:** how hard the change is to undo, and what it could break.

To use it, ask your agent to write a pull request body. The visuals in the summary come from Dex Horthy's `show-me` skill ([credits](skills/engineering/pr/CREDITS.md)).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
