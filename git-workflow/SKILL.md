---
name: git-workflow
description: Branch, PR, and squash-merge workflow for pushing changes in any of Ray's repos (goops, OrderFlow, TradeSim), including the GH007 noreply-email fix and stale-remote-branch cleanup. Use when creating a branch, opening a PR, merging a PR, when a push is blocked by GitHub email-privacy protection, or when a merged/deleted branch still shows up locally.
---

Ray's standard workflow for pushing changes to any repo. Default to this without being asked, unless Ray says otherwise for a given repo.

## Standard flow

1. Branch off up-to-date main:
   ```
   git checkout main && git pull && git checkout -b feature/short-description
   ```
2. Commit changes normally on the feature branch. Use meaningful messages; use `Fixes #N` / `Closes #N` to auto-close GitHub Issues on merge where applicable.
3. Push and open a PR via the inline-flag form — never the bare interactive `gh pr create` (it has no confirmation step, and a PR can silently fail to be created if the prompt is left unsubmitted):
   ```
   gh pr create --title "..." --body "..."
   ```
4. Merge with squash and branch cleanup in one step:
   ```
   gh pr merge --squash --delete-branch
   ```
5. Sync back:
   ```
   git checkout main && git pull
   ```

## GH007: email privacy protection blocks push

Symptom: push rejected because the local commit author email is Ray's real Gmail rather than his GitHub noreply address.

Fix:
1. Find your GitHub-issued noreply address at https://github.com/settings/emails (under "Keep my email addresses private") — format is `<id>+<username>@users.noreply.github.com`.
2. Set it for this repo: `git config user.email "<your-noreply-address>"`
3. **Verify it actually landed** in `.git/config` — a first attempt has silently failed to take before. Don't assume the config command succeeded.
4. Re-author the blocked commit: `git commit --amend --reset-author --no-edit`
5. Push again.

## Merged branch still shows up locally (`git branch -a`)

Symptom: after `gh pr merge --squash --delete-branch`, the feature branch is gone on GitHub (verify with `git ls-remote --heads origin` if in doubt) but still appears under `remotes/origin/...` in `git branch -a`.

Cause: this is a stale local remote-tracking ref, not a real branch — `git pull` fetches new/updated refs but doesn't clean up references to branches deleted on the remote. That cleanup only happens with an explicit prune.

Fix, one-time per machine: `git config --global fetch.prune true` — makes every future `fetch`/`pull` auto-prune stale remote-tracking refs, so this stops recurring. (Ray runs git config changes himself — don't run this one unprompted.) Without that config set, the one-off fix is `git fetch --prune`.
