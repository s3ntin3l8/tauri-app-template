# Agent briefing

The short, load-bearing version of this repo's workflow rules. See `CLAUDE.md`
for the fuller picture (layout, conventions).

<!-- briefing:start -->
- **Work in a worktree.** Developer worktrees live under `.wt/`, e.g.
  `.wt/<slug>`. Create one with `make wt name=<slug>` (or `git fetch origin &&
  git worktree add .wt/<slug> -b <slug> origin/main`). A fresh worktree does
  **not** inherit `node_modules` or Rust's `target/` — run `npm ci` in the
  worktree before building.
- **Never commit directly to `main`.** Branch protection has no bypass.
  Always branch off the latest `origin/main` and open a PR.
- **PR title needs a Conventional Commits prefix** (`feat:`, `fix:`, `chore:`,
  ...). This repo squash-merges, so the PR title becomes the commit message on
  `main` — an unprefixed title silently drops out of the changelog.
- **Before pushing, run the full gate:** `make lint && make test && make
  build`. No `typecheck`/`format-check` targets — `cargo fmt --check`/`cargo
  clippy` cover both roles for Rust.
- **Run a review pass on your own diff before declaring done.**
- **File a GitHub issue for anything a plan defers, blocks, or descopes.**
  Before implementing, open one issue per item
  ([Issue Blueprint](.github/ISSUE_TEMPLATE/issue-blueprint.md) format) — a
  footnote in a plan doc is not a durable record.
- **Post-merge:** delete the local and remote branch, and `git worktree
  remove <path>`.
<!-- briefing:end -->

## File size

No source or test file may pass 1200 code lines (blank and comment-only lines excluded; tests count). Files already over the limit are recorded in `.filelength-baseline.json` and may only shrink: put new code in a sibling file and never raise a baseline entry. After splitting a baselined file, run `filelength -update` (install a [release](https://github.com/s3ntin3l8/filelength/releases), or `go run github.com/s3ntin3l8/filelength/cmd/filelength@v0.2.0 -update`). The check runs as the `filelength` pre-commit hook and as the `file-length` CI job, which also refuses an added or raised baseline entry. A new project starts with an empty baseline; keep it that way.
