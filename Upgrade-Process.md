After a repository has onboarded the issue-labeler, the upgrade process is straightforward.

## Capture the commit SHA associated with the release

Viewing the [Releases · dotnet/issue-labeler](https://github.com/dotnet/issue-labeler/releases) page, click the commit SHA associated with the desired release. From the commit's details page, click the icon to copy the full SHA for the commit. The full length commit SHA will be used as the new version reference. Pinning to the commit SHA provides the highest degree of security, and referencing a commit SHA in a workflow requires the full length SHA as short SHAs are not supported in that context.

In this example, we will be upgrading to the [v1.0.1](https://github.com/dotnet/issue-labeler/releases/tag/v1.0.1) release, which is commit [`f0c098669828a134c0313adf3f58c1909e555d86`](https://github.com/dotnet/issue-labeler/commit/f0c098669828a134c0313adf3f58c1909e555d86).

## Edit the labeler workflows

Each of the workflow files created during [[Onboarding]] needs to be updated to reference the new SHA.

1. `labeler-build-predictor.yml`
2. `labeler-cache-retention.yml`
3. `labeler-predict-issues.yml`
4. `labeler-predict-pulls.yml`
5. `labeler-promote.yml` (2 references)
6. `labeler-train.yml`

**Merging these updates will upgrade the issue-labeler to use the new version.** See [Upgrade workflows to issue-labeler v1.0.1 (dotnet/issue-labeler#91)](https://github.com/dotnet/issue-labeler/pull/91) for an example of completing this step.

## Post-upgrade steps

Depending on the nature of the issue-labeler release, some or all of the following additional steps might be appropriate.

1. **Train the models**. If the release offers new capabilities around training the models, use the **Labeler: Train Models** workflow to retrain the repository's models.
2. **Promote Models**. If new models were trained, they will need to be promoted using the **Labeler: Promote Models** workflow.
3. **Build Predictor App**. If the schema for the models was updated or the Predictor app's functional was updated, the **Labeler: Build Predictor App** workflow can be used to rebuild the Predictor app, evicting the previous version from the GitHub Action Cache by selecting the **Force a rebuild of the app** checkbox when triggering the workflow.
