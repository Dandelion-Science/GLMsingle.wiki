# Maintaining the fork

This fork lets us install an upstream project as a regular package from our CodeArtifact, with a small set of our own commits on top: CI, packaging fixes, and fixes not yet released upstream. The same process applies to any fork we publish this way, such as sqlmodel and GLMsingle.

## Branches

| Branch | Contents | How it moves |
|---|---|---|
| `upstream` | An exact copy of the upstream default branch. Never contains our commits. | Fast-forwarded to upstream at each sync |
| `sync/<version>` | `upstream` plus our commits on top | Created fresh for each release |
| `main` | What we release: the tip of the latest `sync/<version>` | Force-pushed to the new sync tip at each release |

Our commits are kept few, small and self-contained, so they can be cherry-picked onto a new upstream:

1. **CI**: `publish.yml` (on a published GitHub release: `uv build`, upload the dists to the release, `uv publish` to the CodeArtifact PyPI store) and a test workflow.
2. **Packaging fixes**, only if upstream's build doesn't work as is.
3. **Fixes** not yet in upstream, if any.
4. **Version bump** to `<upstream version>.postN`, always the last commit.

## Versioning

We release as `<upstream version>.postN`:

- `N` starts at 1 and increases with each release on top of the same upstream version.
- When upstream releases a new version, `N` restarts at 1.
- Each release is a git tag of the same name. The tag keeps old releases reachable after `main` is force-pushed.

## Syncing with upstream

```bash
git fetch upstream-remote                         # the original repository
git push fork upstream-remote/main:upstream       # fast-forward our `upstream`
git checkout -b sync/<new version> upstream-remote/main
git cherry-pick <our commits, except the version bump>   # drop any upstream now contains
# re-do the version bump for <new version>
git push -u fork sync/<new version>
```

Then:

1. Open **one** PR from `sync/<new version>` to `upstream`. Its diff is exactly what we carry, and the test workflow runs on it.
2. When it is green, close the PR **without merging**, because `upstream` must stay a pure copy.
3. Release (see below).

## Adding a fix

1. Commit the fix on a new sync branch, cut from the current `main` or from a fresh sync, before the version bump. Bump to the next `.postN` and follow the same PR → release steps.
2. Also propose the fix upstream, from a personal fork.
3. Once upstream contains it, the next sync drops our copy.

## Releasing

```bash
git push --force-with-lease=main:<current main sha> fork sync/<version>:main
gh release create <version> --target main --title <version> --notes "..."
```

- Publishing the GitHub release triggers `publish.yml`, which uploads the wheel and sdist to the release and to CodeArtifact.
- Check the result: install the package unpinned from the Dandelion index and confirm the new version resolves.

## Rules

- **Never merge into `upstream`**, and never commit to it directly.
- **Don't reference upstream PRs or issues** (`owner/repo#123`) in our PRs, commits or release notes. GitHub would add a backlink on the upstream thread. Describe upstream changes in words or by commit SHA.
- **Keep CI simple.** Use `ubuntu-latest` and the org variables (`ARN_IAM_ROLE_GHA_CORE`, `AWS_REGION`, `CODEARTIFACT_*`), which are already shared with the repository.
- **One PR per sync or release.** Don't open extra PRs for one-off checks.
