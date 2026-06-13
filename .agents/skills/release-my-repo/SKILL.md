---
name: release-my-repo
description: Use for my personal repositories when completing a VERSION-file-based GitHub release branch cycle from a non-default branch. Preflight the clean worktree, current branch, default branch, VERSION SemVer bump, release tag, PR details, and GitHub mergeability; present one explicit approval gate listing all mutating operations; then, only after approval, commit the VERSION bump, push the branch, create and merge the PR, delete the remote branch, tag the merge commit, update the local default branch, delete the old local branch, and recreate that branch from the latest default branch.
---

# Release My Repo

## Overview

Complete the personal release cycle used by repositories that keep their release
version in a root `VERSION` file and merge a non-default branch back into the
repository default branch. This workflow mutates git and GitHub state, so it
must collect facts first and get one explicit approval before any mutation.

## Preconditions

Run only non-mutating checks before approval.

1. Confirm the worktree is clean:

```bash
git status --short --branch
```

Stop if there are uncommitted changes.

2. Detect the target branch. Use the branch named by the user; otherwise use
   the current branch:

```bash
git branch --show-current
```

3. Detect the repository default branch from `origin`:

```bash
git remote show origin | sed -n 's/.*HEAD branch: //p'
```

Stop if the target branch is the default branch, or if the default branch
cannot be detected.

4. Read the current release version:

```bash
test -f VERSION
tr -d '[:space:]' < VERSION
```

Stop if `VERSION` is missing or does not contain SemVer `X.Y.Z`.

5. Determine the next version. Offer `patch`, `minor`, `major`, and explicit
   `X.Y.Z` choices based on the current version.

6. Check that the planned tag does not already exist locally or remotely:

```bash
git tag --list "vX.Y.Z"
git ls-remote --tags origin "vX.Y.Z"
```

Stop if the tag already exists.

## Approval Gate

Before any mutation, present one execution plan and ask for explicit approval.
The plan must include:

- target branch
- base branch
- current `VERSION`
- next `VERSION`
- release tag
- PR title
- PR base and head
- merge method
- exact mutating operations to run:
  - edit `VERSION`
  - commit the version bump
  - push the target branch
  - create a GitHub PR
  - merge the PR
  - delete the remote branch
  - create the release tag on the merge commit
  - push the release tag
  - check out and update the local default branch
  - delete the old local target branch
  - recreate the target branch from the latest default branch

Do not proceed unless the user approves the full plan. One approval is enough
for the normal path. Stop and ask again if any detected branch, version, tag,
PR, mergeability, or commit SHA differs from the approved plan.

## Execution

After approval, execute the approved plan.

1. Write the new version:

```bash
printf '%s\n' "$release_version" > VERSION
cat VERSION
```

2. Commit the version bump:

```bash
git status --short
git diff -- VERSION
git add VERSION
git commit -m "Bump version to $release_version"
```

Stage `CHANGELOG.md` only if it already exists and was intentionally updated
for this release, or if the user explicitly requested a changelog update.

3. Push the target branch:

```bash
git push origin "$target_branch"
```

4. Create the PR:

```bash
gh pr create \
  --base "$base_branch" \
  --head "$target_branch" \
  --title "Release $release_tag" \
  --body "<summary and verification>"
```

5. Verify the PR:

```bash
gh pr view "$pr_number" --json number,baseRefName,headRefName,state,isDraft,mergeable,url
```

Proceed only when the base, head, state, and mergeability match the approved
plan. Stop if the PR is not mergeable, CI is failing, branch protection blocks
the merge, or permissions are insufficient.

6. Merge with a merge commit and delete the remote branch:

```bash
gh pr merge "$pr_number" --merge --delete-branch
```

7. Capture the PR merge commit SHA:

```bash
gh pr view "$pr_number" --json mergeCommit
```

Stop if GitHub does not report a merge commit.

8. Update the local default branch:

```bash
git checkout "$base_branch"
git pull --ff-only origin "$base_branch"
```

9. Tag the merge commit and push the tag:

```bash
git tag "$release_tag" "$merge_sha"
git push origin "$release_tag"
```

10. Delete and recreate the local target branch:

```bash
git branch --list "$target_branch"
git branch -d "$target_branch"
git checkout -b "$target_branch"
```

Skip `git branch -d "$target_branch"` only if the local branch no longer
exists.

## Verification

Run these checks after recreating the branch:

```bash
git branch --show-current
git log --oneline "$base_branch..$target_branch"
git ls-remote --heads origin "$target_branch"
git tag --points-at "$merge_sha"
git ls-remote --tags origin "$release_tag"
git status --short --branch
gh pr view "$pr_number" --json state,mergedAt,mergeCommit,url
cat VERSION
```

Expected results:

- Current branch is the recreated target branch.
- The recreated branch has no commits ahead of the default branch.
- The remote target branch no longer exists.
- The release tag points at the PR merge commit locally and exists remotely.
- The worktree is clean.
- The PR state is `MERGED`.
- `VERSION` contains the approved release version.

## Reporting

Summarize the completed cycle with:

- PR URL and PR number.
- Merge commit SHA.
- Release version and tag.
- Base branch and recreated target branch.
- Whether the remote target branch was deleted.
- Whether the remote release tag exists.
- Whether the local target branch was recreated from the latest default branch.
