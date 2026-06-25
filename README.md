# GitHub Release Skill

A [Claude Code](https://claude.com/claude-code) skill that generates **categorized, conventional-commit-aware release notes** for any GitHub repository, then optionally publishes them as a GitHub Release.

It compares your default branch against the latest version tag, sorts merged PRs into **New Features / Fixes / Package Updates**, suggests a semver bump, prints a copyable preview, optionally reports CI status for the exact release commit, and only ever publishes after an explicit, per-version confirmation.

## Features

- **Categorized notes** from merged PRs using conventional-commit prefixes (`feat`, `fix`, ...), with a label-based fallback for repos that don't use them.
- **Dependency grouping** - Renovate/Dependabot bumps collapse into a *Package Updates* section.
- **Monorepo-friendly** - optional path filter and configurable tag prefix (e.g. `apps/web/v*`) so you can cut per-package releases.
- **Semver suggestion** - patch / minor / major inferred from what's in the diff, always confirmed with you.
- **Copyable preview first** - the full release body is printed in a fenced block with a copy button; nothing is pushed to produce it.
- **CI gate (optional)** - checks whether the exact commit you're about to tag actually passed CI, and gives a risk-weighted recommendation rather than a raw status dump.
- **Hard publish gate** - creating the tag / GitHub Release happens only after you explicitly say "release `<tag>`". Running the skill, approving the version, or "looks good" do **not** count as consent.

## Requirements

- [Claude Code](https://claude.com/claude-code)
- [`gh`](https://cli.github.com/) (GitHub CLI), authenticated (`gh auth status`) with `repo` scope (and `workflow` if your release tags trigger workflows)
- `git`

## Install

### Option A - as a plugin (recommended)

In Claude Code:

```
/plugin marketplace add johankitti/github-release-skill
/plugin install github-release@github-release-skill
```

### Option B - manual copy

Copy the skill folder into any project (or your home config):

```bash
# project-local
git clone https://github.com/johankitti/github-release-skill /tmp/grs
mkdir -p .claude/skills
cp -r /tmp/grs/skills/github-release .claude/skills/

# or user-global
cp -r /tmp/grs/skills/github-release ~/.claude/skills/
```

## Usage

In any repo (or pass a repo explicitly):

```
/github-release
```

The skill will:

1. Find the latest version tag and list PRs merged since.
2. Categorize them and suggest the next version.
3. Print a copyable release-notes preview.
4. Report CI status for the release commit (if applicable).
5. **Ask** whether to publish - and publish only on your explicit yes.

### Monorepos

When invoking, tell it the tag pattern and which paths are in scope, e.g.:

> /github-release - tag pattern `apps/web/v*`, in scope: `apps/web` and `packages/ui`

Only PRs touching those paths are included, and the new tag preserves your prefix.

## How publishing works

Publishing runs `gh release create <tag> --target <branch-HEAD> ...`, which **creates and pushes the tag** at the current default-branch HEAD and attaches the notes. If that tag triggers deploy/publish workflows in your repo, those will fire. This is why the skill never publishes without an explicit, unambiguous confirmation of the exact tag.

## License

[MIT](./LICENSE)
