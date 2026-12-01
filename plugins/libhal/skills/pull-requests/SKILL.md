---
name: pull-requests
description: How libhal commits, pull requests and releases work - commit subjects with version keywords, squash merges, stacked pull requests, writing the description, CI cost, and when releases are cut. Use before committing, opening or updating a pull request in a libhal repository.
---

# Commits, pull requests and releases

The repos' `CONTRIBUTING.md` files are the base rules: an issue for each
pull request (except typo and docs fixes), small single-feature pull
requests, and commit messages per https://cbea.ms/git-commit/.

## Commit subjects drive releases

Subject format: `<gitmoji> (<keyword>) <version dir> <summary>`, for example
`:bug: (patch) v2 Keep an output pin's level when it's reconfigured`.

- `(minor)`: something added to the public API.
- `(patch)`: a fix, a size or speed improvement, or any change under
  `experimental/`.
- No keyword: no release (docs, CI, refactors that change nothing shipped).
- **There is no `(major)` keyword** in repos on the shared `ci`
  `semantic_release.yml`; it fails the release. A maintainer starts a new
  major line by publishing its first tag by hand.
- Only subjects count, bodies are ignored. In a repo with several version
  directories (`v1/`, `v2/`), each line releases from commits touching its
  own directory.
- Never put `[skip ci]` in a commit that reaches the default branch: the
  push then skips the build and the release.

## Merging and history

- Repos squash merge, so the pull request title becomes the commit subject.
  Keep the title in the format above.
- **During review, add commits; don't force-push** unless the maintainer
  asks for a rebase. Merge the base branch in to update.
- **Stacked pull requests:** each one targets the branch below it. After the
  bottom one squash merges, rebase the next onto the default branch
  (`git rebase --onto origin/main <old base head> <branch>`), force-push it
  with `--force-with-lease`, and retarget it to `main`. Ask the maintainer
  before force-pushing a stack.
- When a change spans repos (an interface rename in libhal plus its
  implementations), open the dependent pull requests together, after the
  upstream release exists, and raise each dependent's version floor to it.
  Version ranges pick up the new alpha immediately, so a dependent's
  default branch stops building until its pull request merges.

## The description

Write for someone who only wants to understand the change:

- What it adds or fixes, the API, and key behaviors (a table works well
  for failure to exception mappings).
- **Absolute sizes per function** for what it ships ("constructor is
  48 B"), measured with `llvm-nm -S`, not relative to earlier drafts.
- What was tested on hardware and what wasn't.
- Leave out how you got there: dropped alternatives, review back-and-forth,
  "now X instead of Y". After review changes, rewrite the description as if
  new rather than appending deltas.
- Aim for about a page, even for a large pull request. Implementation
  walk-throughs belong in code comments.

If `gh pr edit` fails with a "Projects (classic) is being deprecated"
GraphQL error, edit through the REST API:
`gh api -X PATCH repos/libhal/<repo>/pulls/<n> -f title=... -F body=@body.md`.

## CI costs money

- Build, test, lint and format locally before pushing. Batch pushes rather
  than pushing each small fix.
- macOS runners are the expensive and scarce ones. A macOS job cancelled
  after waiting with no steps run means no runner was available, not a code
  failure.
- **Don't re-run cancelled release or deploy runs** without asking. A
  maintainer may cancel them on purpose to batch several changes into one
  version.
- Changes to the shared `ci` repo or the toolchain repos affect every repo's
  CI. Discuss them before opening a pull request.
