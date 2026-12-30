---
name: pull-requests
description: How libhal commits, pull requests and releases work - commit subjects with version keywords, squash merges, stacked pull requests, writing the description, CI cost, when releases are cut, and deleting branches after a merge. Use before committing, opening or updating a pull request in a libhal repository.
---

# Commits, pull requests and releases

The base rules are in the shared
[`CONTRIBUTING.md`](https://github.com/libhal/.github/blob/main/CONTRIBUTING.md)
in `libhal/.github`, or in the repo's own `CONTRIBUTING.md` if it has one: an
issue for each pull request (except typo and docs fixes), small single-feature
pull requests, and commit messages per https://cbea.ms/git-commit/.

## Commit subjects drive releases

Subject format: `<gitmoji> (<keyword>) <version dir> <summary>`, for example
`:bug: (patch) v2 Keep an output pin's level when it's reconfigured`.

- `(minor)`: something added to the public API.
- `(patch)`: a fix, a size or speed improvement, or any change under
  `experimental/`.
- No keyword: no release (docs, CI, refactors that change nothing shipped).
- **Only shipped code gets `(patch)` or `(minor)`.** That means code in the
  package that other projects build against: modules, sources, headers and
  the build files that produce the library. Demos, tests, benchmarks, docs,
  CI and scripts never get a keyword, even for a fix or a speedup. Demos show
  how the library works; changing them changes nothing a user gets. A pull
  request that only touches `demos/` has no keyword.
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
- **A change with several parts must be a stack of pull requests**, one for
  each part. Use [GitHub's stacks](https://docs.github.com/en/pull-requests/get-started/stacked-prs-quickstart):
  each pull request targets the branch below it, and is linked to the others.
  - Create it with `gh stack init`, `gh stack add` and `gh stack submit` (the
    `github/gh-stack` extension, gh 2.90 or later), or with the "Create stack"
    option on the website. Setting the base branch alone doesn't link them.
  - Merge from the bottom up. GitHub then rebases and retargets the rest, so
    don't do that by hand.
  - If the stack is out of date, use "Rebase stack" on the website, or
    `gh stack rebase` and `gh stack push`. This force-pushes the branches, so
    ask the maintainer first.
  - All branches must be in the same repo. Stacks don't work from a fork: open
    those pull requests one at a time.
- When a change spans repos (an interface rename in libhal plus its
  implementations), open the dependent pull requests together, after the
  upstream release exists, and raise each dependent's version floor to it.
  Version ranges pick up the new alpha immediately, so a dependent's
  default branch stops building until its pull request merges.

## After a merge, delete the branch

Once a pull request merges, delete its branch and any worktree that holds
it, both on GitHub and in local clones. Do this whenever you learn of a
merge, not only when asked.

- **What counts as merged:** squash merges leave the branch's commits out of
  `main`, so `git branch --merged` misses them. A branch is merged if a
  merged pull request's head contains its tip
  (`gh pr list --state merged --json headRefName,headRefOid`, then
  `git merge-base --is-ancestor <tip> <pr head>`), or if `main` contains its
  tip. A tip that isn't in either has work that would be lost: keep it.
- **Keep** the default and protected branches, any branch an open pull
  request uses as its head or base (stacks), branches with no merged pull
  request, and other people's branches.
- **Remote:** org repos set `delete_branch_on_merge`, so GitHub deletes the
  head branch itself. Delete it with `git push origin --delete <branch>`
  only where that setting is off.
- **Local:** remove the worktree first with `git worktree remove <path>`,
  which refuses one with uncommitted changes; don't delete its directory by
  hand. Then `git branch -D <branch>`: `-D` is needed because squash-merged
  commits aren't in `main`. Finish with `git worktree prune`.
- If the clone's own checkout is on a merged branch and has no uncommitted
  changes, switch it to `main` and fast-forward before deleting.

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

Use this shape so descriptions across the org read the same way. Drop the
sections that don't apply.

1. **Opening paragraph, no heading.** One to three sentences: what the pull
   request adds or fixes, and where it fits. Name the pull requests it's
   stacked on or builds on (`#65`, `libhal/libhal#292`) and any release it
   requires ("requires libhal 5.0.0-alpha.35, for `hal::nanokelvin`").
2. **A `> [!WARNING]` callout** when the code hasn't run on hardware, saying
   what was checked instead ("host tests pass and the demo cross-builds for
   stm32f103c8").
3. **Usage first.** A short code block, with comments showing what each line
   does or returns, before any explanation.
4. **Behavior sections with `##` headings**, named for the content: "Why a
   helper", "API", "Mapping", "Conversions", "Feedback". Use a table when
   several things map to several others: interface call to command,
   failure to exception, field to units. Put the API signature in a code
   block, then a list of its rules.
5. **Lists with bold lead-ins**: `- **Integer promotion:** for a u8 ...`.
   One point per item, in plain sentences.
6. **"Other changes"** for anything a reviewer would otherwise find by
   surprise in the diff: helpers, test fixtures, demo changes, renames.
7. **"Tests"**: how many tests are new and what each covers, the totals
   ("27 tests, 86 assertions"), and that clang-tidy is clean. Name
   compile checks separately.
8. **"Size"** (or "Demo and size"): absolute numbers with the target, build
   type and toolchain ("`rmd_drc` demo, STM32F103C8, MinSizeRel, LLVM 23:
   28,292 B"). Growth over the base branch is fine ("28,292 B to 28,760 B,
   +468 B"), with what the growth covers and whether soft float is linked.
9. **What's left**, last: follow-ups, what other code can switch once this
   is released, what still needs hardware.

Write numbers with separators and units (`2,048`, `33 A`, `µ°/s`). Cite
standards and datasheets by name and section, with a link. Every number in
the description comes from a build or measurement of the pushed code;
update the description after each push that changes one.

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
