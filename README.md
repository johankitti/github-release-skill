<div align="center">

# 🏷️ GitHub Release Skill

### Categorized, conventional-commit-aware release notes for any GitHub repo — drafted, previewed, and published only on your explicit say-so.

[![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-d97757?logo=anthropic&logoColor=white)](https://claude.com/claude-code)
[![License: MIT](https://img.shields.io/badge/License-MIT-3da639.svg)](./LICENSE)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-fe5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org)
[![GitHub CLI](https://img.shields.io/badge/requires-gh%20CLI-181717?logo=github&logoColor=white)](https://cli.github.com/)

</div>

---

Compare your default branch against the latest version tag, sort merged PRs into **New Features / Fixes / Package Updates**, suggest a semver bump, print a copyable preview, optionally gate on CI for the exact release commit — and publish **only** after an explicit, per-version confirmation.

```text
/github-release
```

```markdown
### New Features
* feat: streaming token usage in the status line by @ada in https://github.com/acme/app/pull/412
* feat(parser): support trailing commas by @lin in https://github.com/acme/app/pull/408

### Fixes
* fix: retry on 429 with backoff by @ada in https://github.com/acme/app/pull/410

### Package Updates
* chore(deps): bump undici to 6.21.0 by @renovate[bot] in https://github.com/acme/app/pull/405

**Full Changelog**: https://github.com/acme/app/compare/v1.4.2...v1.5.0
```

> _scanned 14 PRs since `v1.4.2` — kept 4 (2 features / 1 fix / 1 package update), discarded 10._

---

## ✨ Features

| | |
|---|---|
| 🗂️ **Categorized notes** | Merged PRs sorted via conventional-commit prefixes (`feat`, `fix`, …), with a label-based fallback for repos that don't use them. |
| 📦 **Dependency grouping** | Renovate / Dependabot bumps collapse into a single *Package Updates* section. |
| 🧩 **Monorepo-friendly** | Optional path filter and configurable tag prefix (e.g. `pkg-name@v*` or `services/api/v*`) to cut per-package releases. |
| 🔢 **Semver suggestion** | Patch / minor / major inferred from what's in the diff — always confirmed with you. |
| 📋 **Copyable preview first** | The full release body is printed in a fenced block with a copy button; nothing is pushed to produce it. |
| 🚦 **CI gate (optional)** | Checks whether the exact commit you're about to tag actually passed CI, and gives a risk-weighted recommendation — not a raw status dump. |
| 🔒 **Hard publish gate** | Tag + Release happen only after you explicitly say "release `<tag>`". Running the skill, approving the version, or "looks good" do **not** count as consent. |

## 📋 Requirements

- [Claude Code](https://claude.com/claude-code)
- [`gh`](https://cli.github.com/) (GitHub CLI), authenticated (`gh auth status`) with `repo` scope — and `workflow` if your release tags trigger workflows
- `git`

## 📥 Install

<details open>
<summary><b>Option A — as a plugin (recommended)</b></summary>

<br>

In Claude Code:

```text
/plugin marketplace add johankitti/github-release-skill
/plugin install github-release@github-release-skill
```

</details>

<details>
<summary><b>Option B — manual copy</b></summary>

<br>

Copy the skill folder into any project (or your home config):

```bash
git clone https://github.com/johankitti/github-release-skill /tmp/grs

# project-local
mkdir -p .claude/skills
cp -r /tmp/grs/skills/github-release .claude/skills/

# …or user-global
cp -r /tmp/grs/skills/github-release ~/.claude/skills/
```

</details>

## 🚀 Usage

In any repo (or pass a repo explicitly):

```text
/github-release
```

The skill will:

1. 🔍 Find the latest version tag and list PRs merged since.
2. 🗂️ Categorize them and suggest the next version.
3. 📋 Print a copyable release-notes preview.
4. 🚦 Report CI status for the release commit (if applicable).
5. ❓ **Ask** whether to publish — and publish only on your explicit yes.

### Monorepos

When invoking, tell it the tag pattern and which paths are in scope, e.g.:

> `/github-release` — tag pattern `services/api/v*`, in scope: `services/api` and `packages/core`

Only PRs touching those paths are included, and the new tag preserves your prefix.

## ⚙️ How publishing works

Publishing runs:

```bash
gh release create <tag> --target <branch-HEAD> ...
```

This **creates and pushes the tag** at the current default-branch HEAD and attaches the notes. If that tag triggers deploy/publish workflows in your repo, those will fire — which is exactly why the skill never publishes without an explicit, unambiguous confirmation of the exact tag.

## 📄 License

[MIT](./LICENSE) © [Johan Söderberg](https://github.com/johankitti)
