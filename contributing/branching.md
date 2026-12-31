---
description: How branches are named, updated and merged
---

# Branching

`main` is the only long-lived branch, and it is live: `npx skills add` installs from it. Change it only through pull requests.

- **Start from an up-to-date `origin/main`,** and open the pull request against `main`.
- **Name the branch `<type>/<slug>`,** with a [commit type](commits.md#types): `feat/modular-docs-soft-limit`.
- **Keep each branch to one change,** such as one new skill.
- **To pick up new work, merge `origin/main` into your branch.** Don't rebase a branch you have already pushed.
- **Merge the pull request with a merge commit.**
