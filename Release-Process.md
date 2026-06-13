The following process describes the steps of releasing a new version of the Issue Labeler. The steps begin at the stage of the `main` branch containing what is desired to be marked as a new version of the workflows. The release process requires a few iterations capturing multiple commit SHA values to ensure each release is fully pinned to a consistent state through each layer of the architecture.

## Create a new `vX.Y.Z` branch from `main`

The branch name should match the version to be released.

## Run the 'Release' Action

* Choose the `vX.Y.Z` branch created.
* Click 'Run Workflow'

The release workflow publishes the `predictor` app image to GitHub's docker registry and updates the Issue Labeler's Actions that can be referenced by other repositories to encode the image's SHA. Those updated actions will be committed and pushed to the `vX.Y.Z` branch.

> [!IMPORTANT]
> The commit produced by the Release action lands on the `vX.Y.Z` **branch**, advancing its HEAD. The SHA of that branch-HEAD commit is the one consumers must pin to in their `uses:` lines. The release **tag** (created in the next step) points to a separate merge commit and has a different SHA. Consumers should never pin to the tag SHA — always use the branch HEAD SHA shown in the release body. See ["The release tag SHA differs from the branch HEAD SHA"](#the-release-tag-sha-differs-from-the-branch-head-sha) below for details.

## Create a GitHub Release

First, navigate to the `vX.Y.Z` branch and capture the latest commit SHA. The 'Release' process above will have added a commit to that branch for pinning the Docker Container Image's reference. That commit must be used for consumers to reference the new version of Issue Labeler.

The latest commit on the `vX.Y.Z` branch is shown as a placeholder below as `{vX.Y.Z-commit-sha}`.

_Note the commit SHA is different from the SHA256 digest of the predictor app's Docker Container Image._

Using GitHub's Releases feature, draft a new release and choose/enter the following:

* Create a new tag called `vX.Y.Z-release`
* Choose the `vX.Y.Z` branch as the **Target**
* Enter a title in the form of `vX.Y.Z - {Title}`
* In the description, provide the following information to inform consumers how to reference the Issue Labeler's actions by pinning to the commit sha for this new version.

```markdown
## Referencing vX.Y.Z

To reference `dotnet/issue-labeler` vX.Y.Z actions, workflows should pin to the SHA associated with the release as follows:

* `uses: dotnet/issue-labeler/download@{vX.Y.Z-commit-sha} # vX.Y.Z`
* `uses: dotnet/issue-labeler/train@{vX.Y.Z-commit-sha} # vX.Y.Z`
* `uses: dotnet/issue-labeler/test@{vX.Y.Z-commit-sha} # vX.Y.Z`
* `uses: dotnet/issue-labeler/promote@{vX.Y.Z-commit-sha} # vX.Y.Z`
* `uses: dotnet/issue-labeler/restore@{vX.Y.Z-commit-sha} # vX.Y.Z`
* `uses: dotnet/issue-labeler/predict@{vX.Y.Z-commit-sha} # vX.Y.Z`


```

## Validate SHA consistency before publishing

Before publishing the release (or before merging any post-release patch commits to the `vX.Y.Z` branch), confirm the SHA pinned in every `uses:` line across the workflow templates on the `vX.Y.Z` branch matches the SHA shown in the release body. A scripted check is sufficient:

```bash
# Replace EXPECTED with the {vX.Y.Z-commit-sha} that the release body advertises
EXPECTED="<sha>"
cd <issue-labeler clone>
git checkout "$EXPECTED"

# Find any 'uses: dotnet/issue-labeler/<action>@<sha>' line whose SHA is not EXPECTED.
# If anything is printed, the templates and release body are out of sync.
grep -rIn 'dotnet/issue-labeler/[a-z]\+@' .github/workflows \
  | grep -v "$EXPECTED" \
  && echo "::error:: mismatched SHA above"
```

Past patch cycles have produced situations where the release body advertised one SHA while the workflow templates were pinned to a different SHA. This check catches that class of mistake before consumers copy the wrong reference.

## The release tag SHA differs from the branch HEAD SHA

When GitHub creates the release using "Target: `vX.Y.Z`", it generates a **merge commit** that becomes the target of the `vX.Y.Z-release` tag. That merge commit has a different SHA from the `vX.Y.Z` branch HEAD.

* **`vX.Y.Z` branch HEAD** — the canonical SHA to pin to. This is what the release body advertises and what every `uses:` line in this wiki references.
* **`vX.Y.Z-release` tag** — points to the merge commit created when the release was published. **Do not pin to this SHA.**

For v2.1.0 these two SHAs are concretely:

| Ref | SHA |
|---|---|
| `v2.1.0` branch HEAD | `460bc0f9b7a7349547c8567d2ebf752453f044a1` |
| `v2.1.0-release` tag (merge commit) | `4f6f91ffc62ec248f8f538a6d222eebe7a95a460` |

If a post-release patch is required (for example, to fix a workflow template), commit the change to the `vX.Y.Z` branch (which advances the branch HEAD), update the release body's `uses:` lines to the new branch-HEAD SHA, and re-run the SHA-consistency check above. The release tag does not need to be moved.
