---
name: refresh-nightly
description: >-
  Update main or master, rebase the current branch on top of it, resolve any
  merge conflicts, force-push the rebased branch, and bundle the macOS app on
  the nightly channel. Use when the user asks to refresh nightly, rebase onto
  main/master and rebuild nightly, or invoke the refresh-nightly skill.
---

# Refresh Nightly

Sync the repository's default branch (`main` or `master`), rebase the current feature branch on top of it (resolving any conflicts), force-push the rebased branch, and bundle the macOS app using the `nightly` channel.

## Workflow

### 1. Inspect Repository State

Verify you are inside a Git repository on macOS (`uname -s` is `Darwin`) and inspect the current state:

```bash
git rev-parse --show-toplevel
git branch --show-current
git status --porcelain
git remote -v
```

- **Detached HEAD:** If `git branch --show-current` is empty, stop and ask the user which branch to refresh.
- **Already on `main` or `master`:** Stop and ask the user whether to switch to a feature branch first, or simply pull the default branch and bundle without rebasing/force-pushing it.
- **Uncommitted changes:** If `git status --porcelain` is non-empty, stash everything before switching branches:
  ```bash
  git stash push -u -m "refresh-nightly: temporary stash"
  ```
  Remember to run `git stash pop` after the rebase completes (and resolve any conflicts if they occur).

### 2. Pull `main` or `master`

Fetch remotes with pruning and determine the base branch (`main` or `master`) and source remote:

```bash
git fetch --prune origin
# If an `upstream` remote exists:
git fetch --prune upstream
```

1. **Choose `<remote>`:** Use `upstream` if an `upstream` remote exists and carries the base branch; otherwise use `origin`.
2. **Choose `<base>` (`main` or `master`):**
   - Prefer `<remote>/HEAD` if set (`git symbolic-ref --short refs/remotes/<remote>/HEAD` -> `main` or `master`).
   - Otherwise check `git show-ref --verify refs/remotes/<remote>/main` then `refs/remotes/<remote>/master` (or local `refs/heads/main` then `refs/heads/master` if no remote exists).
   - If neither `main` nor `master` exists, stop and ask the user which base branch to use.
3. **Update local `<base>`:**
   ```bash
   git checkout <base>
   git pull --ff-only <remote> <base>
   ```
   - If `git pull --ff-only <remote> <base>` fails because local `<base>` diverged, check `git log --oneline <remote>/<base>..<base>`. If it has unique local commits, stop and ask the user before resetting `<base>`.

### 3. Rebase Current Branch and Merge Any Conflicts

Switch back to the original branch and rebase it onto `<base>`:

```bash
git checkout <current-branch>
git rebase <base>
```

If `git rebase` stops with conflicts, resolve every conflict iteratively until the rebase completes:

1. List conflicted files:
   ```bash
   git diff --name-only --diff-filter=U
   ```
2. Read each conflicted file and inspect context on both sides (`git show REBASE_HEAD` and recent `<base>` commits touching the file if needed) so both the upstream `<base>` changes and the branch's intent are preserved.
3. Edit the conflicted files to merge both sides cleanly and verify no conflict markers remain (`<<<<<<<`, `=======`, `>>>>>>>`).
   - If a conflict introduces an ambiguous semantic or architectural choice you cannot resolve with high confidence, stop and ask the user.
4. Stage resolved files and continue:
   ```bash
   git add <resolved-files>
   GIT_EDITOR=true git rebase --continue
   ```
5. Repeat until `git rebase` finishes.
6. If changes were stashed in Step 1, pop them now (`git stash pop`) and resolve any resulting conflicts cleanly.

Verify the rebased branch before pushing:

```bash
git status -sb
test "$(git merge-base <base> HEAD)" = "$(git rev-parse <base>)"
```

### 4. Force-Push the Rebased Branch

Determine the push remote (the branch's configured `branch.<current-branch>.remote`, defaulting to `origin`) and force-push with lease:

```bash
git push --force-with-lease <push-remote> <current-branch>
```

- If the branch does not have an upstream tracking branch yet, use `git push -u --force-with-lease <push-remote> <current-branch>`.
- If `--force-with-lease` fails due to a stale remote-tracking ref or unexpected remote commits, fetch `<push-remote> <current-branch>` and inspect `git log --oneline HEAD..@{u}` before confirming whether to force-push.

### 5. Bundle the macOS App with Nightly Channel

The bundle command, target format (e.g., `.app` vs `.dmg`), and nightly channel/release flags depend on the repository. Inspect the current repository to discover its macOS bundling and `nightly` channel conventions before running the build:

1. **Discover the build/bundle mechanism:**
   Inspect repo manifests, scripts, and CI workflows—such as:
   - `package.json` (build/dist/bundle scripts)
   - `scripts/`, `script/`, `Makefile`, `Justfile`, `Cargo.toml`
   - `.github/workflows/` (release or macOS desktop build workflows)
   - `README.md`, `CONTRIBUTING.md`, or `docs/`

2. **Identify how the `nightly` channel and target release flags are passed:**
   Determine the exact flags, environment variables, or config files the repo expects—for example:
   - CLI flags or version-resolution helpers (e.g., `--channel nightly`, a nightly version string passed to a build/artifact script, or target flags like `.app`/`.dmg`/install). Check `/Applications` for an existing ad-hoc signed nightly `.app` to see whether a local-install flag (e.g., `-i`) is the expected target.
   - Environment variables (e.g., `CHANNEL=nightly`, `RELEASE_CHANNEL=nightly`, `NIGHTLY=1`)
   - Channel/config files (e.g., a `RELEASE_CHANNEL` file or bundle metadata section). Check whether the branch already sets it to `nightly`; only if you temporarily modify a tracked file for the build, restore its original contents afterward so the working tree stays clean.

3. **Run the macOS nightly bundle:**
   Execute the repo's macOS bundle command using the discovered `nightly` channel configuration. Set `TERM=xterm-256color` if `TERM` is `dumb` or unset—bundling tools such as `cargo-bundle` panic with `Error(Term(ColorOutOfRange))` under `TERM=dumb`. If a bundle script fails mid-run after temporarily patching a tracked manifest (for example, leaving a `*.backup` file next to a modified `Cargo.toml`), clean up the backup and restore the manifest before retrying. If no macOS nightly bundle setup exists, or if multiple targets/flags are ambiguous with no clear default, stop and ask the user.

### 6. Verify and Report

Confirm the final git state and verify the produced macOS nightly artifact exists on disk:

```bash
git status -sb
git log -n 3 --oneline
```

Report to the user:
- Base branch pulled (`<remote>/<base>` @ short SHA)
- Rebased branch name, number of commits rebased, and any conflicts resolved
- Force-push target (`<push-remote>/<current-branch>`) and new `HEAD` SHA
- Nightly bundle command run and exact path(s) of the generated `.dmg` / `.app` artifact
