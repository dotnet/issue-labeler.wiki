Repositories can onboard the Issue Labeler by configuring the necessary settings in the repository and creating the necessary GitHub workflows using the reference examples below. Once the workflows are merged into the repository, only a few steps are necessary to train and promote the models for predictions to begin. The entire process typically takes less than 2 hours for very large repositories.

The reference workflow snippets on this page mirror the v2.1.0 reference workflows at [`dotnet/issue-labeler/.github/workflows`](https://github.com/dotnet/issue-labeler/tree/v2.1.0/.github/workflows). For organizations that prefer to start from packaged workflow templates instead of copy/paste, equivalent templates are also published in [`dotnet/.github/workflow-templates`](https://github.com/dotnet/.github/tree/main/workflow-templates) (those templates are updated independently of this wiki — see the wiki's [Release Process](https://github.com/dotnet/issue-labeler/wiki/Release-Process) page and the `dotnet/.github` repository for current status). The snippets here are intentionally pinned to a specific Issue Labeler version so consumers can compare against a stable reference.

> [!IMPORTANT]
> All `uses:` lines below pin to the v2.1.0 release SHA `98f1d9b85686147ffdc155547cdd3469546c4e26` (the SHA advertised in the [v2.1.0 release body](https://github.com/dotnet/issue-labeler/releases/tag/v2.1.0-release), and the SHA the `v2.1.0-release` tag points to). Always pin to a full-length commit SHA — short SHAs are not supported by GitHub Actions in this context, and tag references are not as secure. See the [FAQ](https://github.com/dotnet/issue-labeler/wiki/FAQ) for details.

## Required GitHub Actions settings

Using the Issue Labeler's GitHub Actions requires some settings in GitHub to be configured before onboarding can be completed.

Starting from the repository to be onboarded, navigate to **Settings > Actions > General** (https://github.com/org/repo/settings/actions).

### Actions permissions

These are the only settings required for running the Issue Labeler workflows.

* Choose: **Allow enterprise, and select non-enterprise, actions and reusable workflows**
    * Enable: **Allow actions created by GitHub**
    * *If onboarding a repository outside the `dotnet` organization*, enable: **Allow specified actions and reusable workflows:** `dotnet/issue-labeler/*`
* Click **Save**

### Approval for running fork pull request workflows from contributors

_While unrelated to Issue Labeler_, it is recommended to select **Require approval for all external contributors**. If a pull request from an external contributor prompts for approving its workflow runs, the PR's code should be thoroughly reviewed before approving the workflow run, as there are security implications to consider and it is not typical for pull requests to require such approvals unless the PR is expected to introduce new GitHub workflows.

Reference documentation:

* [Approving workflow runs from public forks - GitHub Docs](https://docs.github.com/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/approving-workflow-runs-from-public-forks)
* [Security hardening for GitHub Actions - GitHub Docs](https://docs.github.com/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions#using-codeowners-to-monitor-changes)
* [Keeping your GitHub Actions and workflows secure Part 1: Preventing pwn requests | GitHub Security Lab](https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/)

### Workflow permissions

_While unrelated to Issue Labeler_, it is recommended to disable **Allow GitHub Actions to create and approve pull requests** unless the repository has explicitly configured a workflow for such purpose.

## Optional repository configuration variables

The reference workflows below read a small set of repository-level configuration variables (under **Settings > Secrets and variables > Actions > Variables**). All of them are optional — each one falls back to a sensible default. They are documented here once so they don't need repeating in each workflow snippet.

| Variable | Read by | Purpose | Default if unset |
|---|---|---|---|
| `ISSUE_LABELER_PREDICTION_THRESHOLD` | training, predict workflows | Default minimum confidence score for all prediction types | `0.15` |
| `ISSUE_LABELER_PREDICTION_THRESHOLD_ISSUES` | training, predict (issues) | Per-type override for issues | falls back to `ISSUE_LABELER_PREDICTION_THRESHOLD`, then `0.15` |
| `ISSUE_LABELER_PREDICTION_THRESHOLD_PULLS` | training, predict (pulls) | Per-type override for pull requests | falls back to `ISSUE_LABELER_PREDICTION_THRESHOLD`, then `0.15` |
| `ISSUE_LABELER_PREDICTION_THRESHOLD_DISCUSSIONS` | training, predict (discussions) | Per-type override for discussions | falls back to `ISSUE_LABELER_PREDICTION_THRESHOLD`, then `0.15` |
| `ISSUE_LABELER_MAX_LABELS` | predict workflows | Default maximum number of labels to apply per item (1–10) | `1` |
| `ISSUE_LABELER_MAX_LABELS_ISSUES` | predict (issues) | Per-type override for issues | falls back to `ISSUE_LABELER_MAX_LABELS`, then `1` |
| `ISSUE_LABELER_MAX_LABELS_PULLS` | predict (pulls) | Per-type override for pull requests | falls back to `ISSUE_LABELER_MAX_LABELS`, then `1` |
| `ISSUE_LABELER_MAX_LABELS_DISCUSSIONS` | predict (discussions) | Per-type override for discussions | falls back to `ISSUE_LABELER_MAX_LABELS`, then `1` |

Using these variables lets a repository tune prediction behavior without editing workflow YAML.

## GitHub Workflows to add

With the required GitHub Actions settings configured, the Issue Labeler can be onboarded by adding the following workflow files into your repository. This is entirely self-service.

Repositories that do not use GitHub Discussions can omit the `labeler-predict-discussions.yml` workflow and the Discussions-related jobs in `labeler-train.yml` and `labeler-promote.yml`.

### `/.github/workflows/labeler-train.yml`

This single workflow is manually triggered from the Actions page. Training can be scoped to issues, discussions, pull requests, or all (default). The 'Download Data', 'Train Model', and 'Test Model' steps can be run individually, or all steps can be run (default).

When using the defaults to process all steps for all types, the single workflow run will do all the work necessary to prepare a repository for predicting labels on issues, discussions, and pull requests. Repositories with around 100,000 issues/pulls typically complete the training process in about 2 hours.

Configuration changes to be made to the reference example:

1. `env: LABEL_PREFIX`: Change the value to match the area label naming convention for the repository. The prefix must end in something other than a letter or number.
2. `env: EXCLUDED_AUTHORS`: Optionally set a comma-separated list of author logins (e.g., bots or service accounts) whose issues, discussions, and pull requests should be excluded from the training data and test comparison.

By default, the workflow will save the new data and models into `staged` slots within the cache. The approach of training new models into a `staged` slot enables the new model to be tested without disrupting ongoing labeling in the repository. Once a new model is confirmed to meet expectations, it can be promoted to 'ACTIVE'.

> [!NOTE]
> The trainer requires at least **10 rows** in a downloaded TSV before it will train a model. The workflow has `check-issues-data`, `check-pulls-data`, and `check-discussions-data` jobs that inspect the downloaded data and gracefully skip the corresponding train/test jobs when there are too few rows. This is normal for repositories that don't yet have applied area labels for one of the types.

```yml
# Train the Issues, Discussions, and Pull Requests models for label prediction
name: "Labeler: Training"

on:
  workflow_dispatch:
    inputs:
      type:
        description: "Issues, Discussions, or Pull Requests"
        type: choice
        required: true
        default: "All"
        options:
          - "All"
          - "Issues"
          - "Discussions"
          - "Pull Requests"

      steps:
        description: "Training Steps"
        type: choice
        required: true
        default: "All"
        options:
          - "All"
          - "Download Data"
          - "Train Model"
          - "Test Model"

      repository:
        description: "The org/repo to download data from. Defaults to the current repository."
      limit:
        description: "Max number of items to download for training/testing the model (newest items are used). Defaults to the max number of pages times the page size."
        type: number
      page_size:
        description: "Number of items per page in GitHub API requests. Defaults to 100 for issues, 25 for pull requests."
        type: number
      page_limit:
        description: "Maximum number of pages to download for training/testing the model. Defaults to 1000 for issues, 4000 for pull requests."
        type: number
      cache_key_suffix:
        description: "The cache key suffix to use for staged data/models (use 'ACTIVE' to bypass staging). Defaults to 'staged'."
        required: true
        default: "staged"

permissions: {}

env:
  CACHE_KEY: ${{ github.event.inputs.cache_key_suffix }}
  REPOSITORY: ${{ github.event.inputs.repository || github.repository }}
  LABEL_PREFIX: "area-"
  THRESHOLD_ISSUES: ${{ vars.ISSUE_LABELER_PREDICTION_THRESHOLD_ISSUES || vars.ISSUE_LABELER_PREDICTION_THRESHOLD || '0.15' }}
  THRESHOLD_PULLS: ${{ vars.ISSUE_LABELER_PREDICTION_THRESHOLD_PULLS || vars.ISSUE_LABELER_PREDICTION_THRESHOLD || '0.15' }}
  THRESHOLD_DISCUSSIONS: ${{ vars.ISSUE_LABELER_PREDICTION_THRESHOLD_DISCUSSIONS || vars.ISSUE_LABELER_PREDICTION_THRESHOLD || '0.15' }}
  LIMIT: ${{ github.event.inputs.limit }}
  PAGE_SIZE: ${{ github.event.inputs.page_size }}
  PAGE_LIMIT: ${{ github.event.inputs.page_limit }}

  # Comma-separated list of authors to exclude from training data and the test
  # comparison. Useful for skipping bots or service accounts whose issues/pulls
  # should not influence the model. Leave empty to include data from all authors.
  EXCLUDED_AUTHORS: ""

jobs:
  download-issues:
    if: ${{ contains(fromJSON('["All", "Issues"]'), github.event.inputs.type) && contains(fromJSON('["All", "Download Data"]'), github.event.inputs.steps) }}
    runs-on: ubuntu-latest
    permissions:
      issues: read
    steps:
      - name: "Download Issues"
        uses: dotnet/issue-labeler/download@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          type: "issues"
          cache_key: ${{ env.CACHE_KEY }}
          repository: ${{ env.REPOSITORY }}
          label_prefix: ${{ env.LABEL_PREFIX }}
          limit: ${{ env.LIMIT }}
          page_size: ${{ env.PAGE_SIZE }}
          page_limit: ${{ env.PAGE_LIMIT }}
          excluded_authors: ${{ env.EXCLUDED_AUTHORS }}
        env:
          GITHUB_TOKEN: ${{ github.token }}

  download-pulls:
    if: ${{ contains(fromJSON('["All", "Pull Requests"]'), github.event.inputs.type) && contains(fromJSON('["All", "Download Data"]'), github.event.inputs.steps) }}
    runs-on: ubuntu-latest
    permissions:
      pull-requests: read
    steps:
      - name: "Download Pull Requests"
        uses: dotnet/issue-labeler/download@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          type: "pulls"
          cache_key: ${{ env.CACHE_KEY }}
          repository: ${{ env.REPOSITORY }}
          label_prefix: ${{ env.LABEL_PREFIX }}
          limit: ${{ env.LIMIT }}
          page_size: ${{ env.PAGE_SIZE }}
          page_limit: ${{ env.PAGE_LIMIT }}
          excluded_authors: ${{ env.EXCLUDED_AUTHORS }}
        env:
          GITHUB_TOKEN: ${{ github.token }}

  download-discussions:
    if: ${{ contains(fromJSON('["All", "Discussions"]'), github.event.inputs.type) && contains(fromJSON('["All", "Download Data"]'), github.event.inputs.steps) }}
    runs-on: ubuntu-latest
    permissions:
      discussions: read
    steps:
      - name: "Download Discussions"
        uses: dotnet/issue-labeler/download@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          type: "discussions"
          cache_key: ${{ env.CACHE_KEY }}
          repository: ${{ env.REPOSITORY }}
          label_prefix: ${{ env.LABEL_PREFIX }}
          limit: ${{ env.LIMIT }}
          page_size: ${{ env.PAGE_SIZE }}
          page_limit: ${{ env.PAGE_LIMIT }}
          excluded_authors: ${{ env.EXCLUDED_AUTHORS }}
        env:
          GITHUB_TOKEN: ${{ github.token }}

  check-issues-data:
    if: ${{ always() && contains(fromJSON('["All", "Issues"]'), github.event.inputs.type) && contains(fromJSON('["All", "Train Model", "Test Model"]'), github.event.inputs.steps) && contains(fromJSON('["success", "skipped"]'), needs.download-issues.result) }}
    runs-on: ubuntu-latest
    permissions: {}
    needs: download-issues
    outputs:
      has_training_data: ${{ steps.check.outputs.has_training_data }}
    steps:
      - name: "Restore Issue Data from Cache"
        uses: actions/cache/restore@27d5ce7f107fe9357f9df03efb73ab90386fccae # v5.0.5
        with:
          path: labeler-cache/issues-data.tsv
          key: issue-labeler/data/issues/${{ env.CACHE_KEY }}
          fail-on-cache-miss: true

      - name: "Check Issue Training Data"
        id: check
        shell: bash
        run: |
          line_count=$(wc -l < labeler-cache/issues-data.tsv)
          if [[ "$line_count" -ge 10 ]]; then
            echo "has_training_data=true" >> "$GITHUB_OUTPUT"
          else
            echo "has_training_data=false" >> "$GITHUB_OUTPUT"
            echo "> [!NOTE]" >> "$GITHUB_STEP_SUMMARY"
            echo "> Issue training skipped because only $line_count line(s) were found in the downloaded TSV, and the trainer requires at least 10." >> "$GITHUB_STEP_SUMMARY"
          fi

  check-pulls-data:
    if: ${{ always() && contains(fromJSON('["All", "Pull Requests"]'), github.event.inputs.type) && contains(fromJSON('["All", "Train Model", "Test Model"]'), github.event.inputs.steps) && contains(fromJSON('["success", "skipped"]'), needs.download-pulls.result) }}
    runs-on: ubuntu-latest
    permissions: {}
    needs: download-pulls
    outputs:
      has_training_data: ${{ steps.check.outputs.has_training_data }}
    steps:
      - name: "Restore Pull Request Data from Cache"
        uses: actions/cache/restore@27d5ce7f107fe9357f9df03efb73ab90386fccae # v5.0.5
        with:
          path: labeler-cache/pulls-data.tsv
          key: issue-labeler/data/pulls/${{ env.CACHE_KEY }}
          fail-on-cache-miss: true

      - name: "Check Pull Request Training Data"
        id: check
        shell: bash
        run: |
          line_count=$(wc -l < labeler-cache/pulls-data.tsv)
          if [[ "$line_count" -ge 10 ]]; then
            echo "has_training_data=true" >> "$GITHUB_OUTPUT"
          else
            echo "has_training_data=false" >> "$GITHUB_OUTPUT"
            echo "> [!NOTE]" >> "$GITHUB_STEP_SUMMARY"
            echo "> Pull request training skipped because only $line_count line(s) were found in the downloaded TSV, and the trainer requires at least 10." >> "$GITHUB_STEP_SUMMARY"
          fi

  check-discussions-data:
    if: ${{ always() && contains(fromJSON('["All", "Discussions"]'), github.event.inputs.type) && contains(fromJSON('["All", "Train Model", "Test Model"]'), github.event.inputs.steps) && contains(fromJSON('["success", "skipped"]'), needs.download-discussions.result) }}
    runs-on: ubuntu-latest
    permissions: {}
    needs: download-discussions
    outputs:
      has_training_data: ${{ steps.check.outputs.has_training_data }}
    steps:
      - name: "Restore Discussion Data from Cache"
        uses: actions/cache/restore@27d5ce7f107fe9357f9df03efb73ab90386fccae # v5.0.5
        with:
          path: labeler-cache/discussions-data.tsv
          key: issue-labeler/data/discussions/${{ env.CACHE_KEY }}
          fail-on-cache-miss: true

      - name: "Check Discussion Training Data"
        id: check
        shell: bash
        run: |
          line_count=$(wc -l < labeler-cache/discussions-data.tsv)
          if [[ "$line_count" -ge 10 ]]; then
            echo "has_training_data=true" >> "$GITHUB_OUTPUT"
          else
            echo "has_training_data=false" >> "$GITHUB_OUTPUT"
            echo "> [!NOTE]" >> "$GITHUB_STEP_SUMMARY"
            echo "> Discussion training skipped because only $line_count line(s) were found in the downloaded TSV, and the trainer requires at least 10." >> "$GITHUB_STEP_SUMMARY"
          fi

  train-issues:
    if: ${{ always() && contains(fromJSON('["All", "Issues"]'), github.event.inputs.type) && contains(fromJSON('["All", "Train Model"]'), github.event.inputs.steps) && needs.check-issues-data.outputs.has_training_data == 'true' && contains(fromJSON('["success", "skipped"]'), needs.download-issues.result) }}
    runs-on: ubuntu-latest
    permissions: {}
    needs:
      - download-issues
      - check-issues-data
    steps:
      - name: "Train Model for Issues"
        uses: dotnet/issue-labeler/train@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          type: "issues"
          data_cache_key: ${{ env.CACHE_KEY }}
          model_cache_key: ${{ env.CACHE_KEY }}

  train-pulls:
    if: ${{ always() && contains(fromJSON('["All", "Pull Requests"]'), github.event.inputs.type) && contains(fromJSON('["All", "Train Model"]'), github.event.inputs.steps) && needs.check-pulls-data.outputs.has_training_data == 'true' && contains(fromJSON('["success", "skipped"]'), needs.download-pulls.result) }}
    runs-on: ubuntu-latest
    permissions: {}
    needs:
      - download-pulls
      - check-pulls-data
    steps:
      - name: "Train Model for Pull Requests"
        uses: dotnet/issue-labeler/train@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          type: "pulls"
          data_cache_key: ${{ env.CACHE_KEY }}
          model_cache_key: ${{ env.CACHE_KEY }}

  train-discussions:
    if: ${{ always() && contains(fromJSON('["All", "Discussions"]'), github.event.inputs.type) && contains(fromJSON('["All", "Train Model"]'), github.event.inputs.steps) && needs.check-discussions-data.outputs.has_training_data == 'true' && contains(fromJSON('["success", "skipped"]'), needs.download-discussions.result) }}
    runs-on: ubuntu-latest
    permissions: {}
    needs:
      - download-discussions
      - check-discussions-data
    steps:
      - name: "Train Model for Discussions"
        uses: dotnet/issue-labeler/train@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          type: "discussions"
          data_cache_key: ${{ env.CACHE_KEY }}
          model_cache_key: ${{ env.CACHE_KEY }}

  test-issues:
    if: ${{ always() && contains(fromJSON('["All", "Issues"]'), github.event.inputs.type) && contains(fromJSON('["All", "Test Model"]'), github.event.inputs.steps) && needs.check-issues-data.outputs.has_training_data == 'true' && contains(fromJSON('["success", "skipped"]'), needs.train-issues.result) }}
    runs-on: ubuntu-latest
    permissions:
      issues: read
    needs:
      - check-issues-data
      - train-issues
    steps:
      - name: "Test Model for Issues"
        uses: dotnet/issue-labeler/test@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          type: "issues"
          cache_key: ${{ env.CACHE_KEY }}
          repository: ${{ env.REPOSITORY }}
          label_prefix: ${{ env.LABEL_PREFIX }}
          threshold: ${{ env.THRESHOLD_ISSUES }}
          limit: ${{ env.LIMIT }}
          page_size: ${{ env.PAGE_SIZE }}
          page_limit: ${{ env.PAGE_LIMIT }}
          excluded_authors: ${{ env.EXCLUDED_AUTHORS }}
        env:
          GITHUB_TOKEN: ${{ github.token }}

  test-pulls:
    if: ${{ always() && contains(fromJSON('["All", "Pull Requests"]'), github.event.inputs.type) && contains(fromJSON('["All", "Test Model"]'), github.event.inputs.steps) && needs.check-pulls-data.outputs.has_training_data == 'true' && contains(fromJSON('["success", "skipped"]'), needs.train-pulls.result) }}
    runs-on: ubuntu-latest
    permissions:
      pull-requests: read
    needs:
      - check-pulls-data
      - train-pulls
    steps:
      - name: "Test Model for Pull Requests"
        uses: dotnet/issue-labeler/test@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          type: "pulls"
          cache_key: ${{ env.CACHE_KEY }}
          repository: ${{ env.REPOSITORY }}
          label_prefix: ${{ env.LABEL_PREFIX }}
          threshold: ${{ env.THRESHOLD_PULLS }}
          limit: ${{ env.LIMIT }}
          page_size: ${{ env.PAGE_SIZE }}
          page_limit: ${{ env.PAGE_LIMIT }}
          excluded_authors: ${{ env.EXCLUDED_AUTHORS }}
        env:
          GITHUB_TOKEN: ${{ github.token }}

  test-discussions:
    if: ${{ always() && contains(fromJSON('["All", "Discussions"]'), github.event.inputs.type) && contains(fromJSON('["All", "Test Model"]'), github.event.inputs.steps) && needs.check-discussions-data.outputs.has_training_data == 'true' && contains(fromJSON('["success", "skipped"]'), needs.train-discussions.result) }}
    runs-on: ubuntu-latest
    permissions:
      discussions: read
    needs:
      - check-discussions-data
      - train-discussions
    steps:
      - name: "Test Model for Discussions"
        uses: dotnet/issue-labeler/test@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          type: "discussions"
          cache_key: ${{ env.CACHE_KEY }}
          repository: ${{ env.REPOSITORY }}
          label_prefix: ${{ env.LABEL_PREFIX }}
          threshold: ${{ env.THRESHOLD_DISCUSSIONS }}
          limit: ${{ env.LIMIT }}
          page_size: ${{ env.PAGE_SIZE }}
          page_limit: ${{ env.PAGE_LIMIT }}
          excluded_authors: ${{ env.EXCLUDED_AUTHORS }}
        env:
          GITHUB_TOKEN: ${{ github.token }}
```

### `/.github/workflows/labeler-promote.yml`

This workflow promotes issue, pull request, and/or discussion models into the `ACTIVE` cache slot to be used by predictions. The approach of training new models into a `staged` slot enables the new model to be tested without disrupting ongoing labeling in the repository. Once a new model is confirmed to meet expectations, it can be promoted.

```yml
# Promote a model from staging to 'ACTIVE', backing up the currently 'ACTIVE' model
name: "Labeler: Promotion"

on:
  # Dispatched via the Actions UI, promotes the staged models from
  # a staged slot into the prediction environment
  workflow_dispatch:
    inputs:
      issues:
        description: "Issues: Promote Model"
        type: boolean
        required: true
      pulls:
        description: "Pulls: Promote Model"
        type: boolean
        required: true
      discussions:
        description: "Discussions: Promote Model"
        type: boolean
        required: true
      staged_key:
        description: "The cache key suffix to use for promoting a staged model to 'ACTIVE'. Defaults to 'staged'."
        required: true
        default: "staged"
      backup_key:
        description: "The cache key suffix to use for backing up the currently active model. Defaults to 'backup'."
        required: false
        default: "backup"

permissions: {}

jobs:
  promote-issues:
    if: ${{ github.event.inputs.issues == 'true' }}
    runs-on: ubuntu-latest
    permissions:
      actions: write
    steps:
      - name: "Promote Model for Issues"
        uses: dotnet/issue-labeler/promote@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          type: "issues"
          staged_key: ${{ github.event.inputs.staged_key }}
          backup_key: ${{ github.event.inputs.backup_key }}

  promote-pulls:
    if: ${{ github.event.inputs.pulls == 'true' }}
    runs-on: ubuntu-latest
    permissions:
      actions: write
    steps:
      - name: "Promote Model for Pull Requests"
        uses: dotnet/issue-labeler/promote@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          type: "pulls"
          staged_key: ${{ github.event.inputs.staged_key }}
          backup_key: ${{ github.event.inputs.backup_key }}

  promote-discussions:
    if: ${{ github.event.inputs.discussions == 'true' }}
    runs-on: ubuntu-latest
    permissions:
      actions: write
    steps:
      - name: "Promote Model for Discussions"
        uses: dotnet/issue-labeler/promote@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          type: "discussions"
          staged_key: ${{ github.event.inputs.staged_key }}
          backup_key: ${{ github.event.inputs.backup_key }}
```

### `/.github/workflows/labeler-predict-issues.yml`

Predict labels for issues as they are opened in the repository. This workflow can also be triggered manually to perform labeling in bulk using ranges of issue numbers.

Configuration changes to be made to the reference example:

1. `env: LABEL_PREFIX`: Change the value to match the area label naming convention for the repository. The prefix must end in something other than a letter or number.
2. `env: DEFAULT_LABEL`: Update the value or remove the line if the repository does not use a default label when no area can be predicted.
3. `env: EXCLUDED_AUTHORS`: Optionally set a comma-separated list of author logins (e.g., bots or service accounts) whose issues should not have labels predicted.

```yml
# Predict labels for Issues using a trained model
name: "Labeler: Predict (Issues)"

on:
  # Only automatically predict area labels when issues are first opened
  issues:
    types: [opened]

  # Allow dispatching the workflow via the Actions UI, specifying ranges of numbers
  workflow_dispatch:
    inputs:
      issues:
        description: "Issue Numbers (comma-separated list of ranges)."
        required: true
      dry_run:
        description: "Run in dry-run mode for manual dispatches. Defaults to 'false'."
        required: false
        type: boolean
        default: false
      cache_key:
        description: "The cache key suffix to use for restoring the model. Defaults to 'ACTIVE'."
        required: true
        default: "ACTIVE"

permissions: {}

env:
  # When triggered automatically by the 'issues: opened' event, allow per-prediction
  # failures to be tolerated so the workflow does not appear red on the Actions list.
  # When triggered manually via workflow_dispatch (typically for bulk labeling), do
  # not tolerate failures so the operator can see and address them.
  ALLOW_FAILURE: ${{ github.event_name != 'workflow_dispatch' }}

  LABEL_PREFIX: "area-"
  THRESHOLD: ${{ vars.ISSUE_LABELER_PREDICTION_THRESHOLD_ISSUES || vars.ISSUE_LABELER_PREDICTION_THRESHOLD || '0.15' }}
  DEFAULT_LABEL: "needs-area-label"
  MAX_LABELS: ${{ vars.ISSUE_LABELER_MAX_LABELS_ISSUES || vars.ISSUE_LABELER_MAX_LABELS || '1' }}

  # Comma-separated list of authors to skip when predicting. Useful for
  # excluding bots or service accounts. Leave empty to label issues from
  # all authors.
  EXCLUDED_AUTHORS: ""

jobs:
  predict-issue-label:
    # Do not automatically run the workflow when the event source is a fork
    if: ${{ github.event_name == 'workflow_dispatch' || !github.event.repository.fork }}
    runs-on: ubuntu-latest
    permissions:
      issues: write
    steps:
      - name: "Restore issues model from cache"
        id: restore-model
        uses: dotnet/issue-labeler/restore@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          type: issues
          fail-on-cache-miss: ${{ !fromJSON(env.ALLOW_FAILURE) }}
          quiet: true
          cache_key: ${{ github.event.inputs.cache_key || 'ACTIVE' }}

      - name: "Predict issue labels"
        id: prediction
        if: ${{ steps.restore-model.outputs.cache-hit == 'true' }}
        uses: dotnet/issue-labeler/predict@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          issues: ${{ github.event.inputs.issues || github.event.issue.number }}
          label_prefix: ${{ env.LABEL_PREFIX }}
          threshold: ${{ env.THRESHOLD }}
          default_label: ${{ env.DEFAULT_LABEL }}
          dry_run: ${{ github.event_name == 'workflow_dispatch' && github.event.inputs.dry_run || 'false' }}
          max_labels: ${{ env.MAX_LABELS }}
          excluded_authors: ${{ env.EXCLUDED_AUTHORS }}
        env:
          GITHUB_TOKEN: ${{ github.token }}
        continue-on-error: ${{ fromJSON(env.ALLOW_FAILURE) }}
```

### `/.github/workflows/labeler-predict-pulls.yml`

Predict labels for pull requests as they are opened in the repository. A five-minute polling schedule provides a fallback for missed labeling. Run manually with ranges of pull request numbers, or leave `pulls` empty to search open pull requests that need labels.

Configuration changes to be made to the reference example:

1. `env: LABEL_PREFIX`: Change the value to match the area label naming convention for the repository. The prefix must end in something other than a letter or number.
2. `env: DEFAULT_LABEL`: Update the value or remove the line if the repository does not use a default label when no area can be predicted.
3. `env: EXCLUDED_AUTHORS`: Optionally set a comma-separated list of author logins (e.g., bots or service accounts) whose pull requests should not have labels predicted.

> [!NOTE]
> This workflow grants both `pull-requests: write` and `issues: write`. The `issues: write` permission is required because GitHub's labels API treats issue and pull request labels uniformly through the same endpoint, and that endpoint requires `issues: write` even when the target is a pull request. The polling job only needs `actions: read` (to find the last successful scheduled run) and `pull-requests: read`.

> [!NOTE]
> GitHub [blocks `pull_request_target` by default](https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/) in public repositories starting December 2, 2026. This example retains that trigger for labeling on opening where it is allowed, with scheduled polling as a fallback.
>
> * Polling checks up to 1000 open pull requests matching the date filter, then selects those without a label starting with `LABEL_PREFIX`. Prediction is skipped when polling returns no pull request numbers.
> * Scheduled polls use the last successful scheduled run's creation time minus five minutes as the update cutoff. With no previous successful scheduled run, or on a manual run without `pulls`, no date filter is used.
> * In this example, scheduled and manual predictions fail on cache misses or prediction errors. The `quiet` setting below enables cache-miss failures in the pinned restore action. Failed scheduled runs do not advance the cutoff. Predictions triggered by `pull_request_target` tolerate cache misses and prediction errors.

```yml
# Predict labels for Pull Requests using a trained model
name: "Labeler: Predict (Pulls)"

on:
  # Per the following documentation:
  # https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#pull_request_target
  #
  # The `pull_request_target` event runs in the context of the base of the pull request, rather
  # than in the context of the merge commit, as the `pull_request` event does. This prevents
  # execution of unsafe code from the head of the pull request that could alter the repository
  # or steal any secrets you use in your workflow. This event allows your workflow to do things
  # like label or comment on pull requests from forks.
  #
  # Only automatically predict area labels when pull requests are first opened
  pull_request_target:
    types: opened

  # Poll for open pull requests that still need labels every 5 minutes, as a fallback
  # for pull requests that were not labeled when they were opened
  schedule:
    - cron: "*/5 * * * *"

  # Allow dispatching the workflow via the Actions UI, specifying ranges of numbers
  # If no pull request numbers are provided, poll up to 1000 open pull requests for missing labels
  workflow_dispatch:
    inputs:
      pulls:
        description: "Pull Request Numbers (comma-separated list of ranges). Leave empty to check up to 1000 open pull requests for missing labels."
        required: false
      dry_run:
        description: "Run in dry-run mode for manual dispatches. Defaults to 'false'."
        required: false
        type: boolean
        default: false
      cache_key:
        description: "The cache key suffix to use for restoring the model. Defaults to 'ACTIVE'."
        required: true
        default: "ACTIVE"

permissions: {}

env:
  # When triggered automatically by the 'pull_request_target: opened' event, allow per-prediction
  # failures to be tolerated so the workflow does not appear red on the Actions list or block PR merge.
  # Scheduled and manually dispatched runs must fail visibly. A failed scheduled run also keeps
  # the poll from advancing past pull requests that were not labeled.
  ALLOW_FAILURE: ${{ github.event_name == 'pull_request_target' }}

  LABEL_PREFIX: "area-"
  THRESHOLD: ${{ vars.ISSUE_LABELER_PREDICTION_THRESHOLD_PULLS || vars.ISSUE_LABELER_PREDICTION_THRESHOLD || '0.15' }}
  DEFAULT_LABEL: "needs-area-label"
  MAX_LABELS: ${{ vars.ISSUE_LABELER_MAX_LABELS_PULLS || vars.ISSUE_LABELER_MAX_LABELS || '1' }}

  # Comma-separated list of authors to skip when predicting. Useful for
  # excluding bots or service accounts. Leave empty to label pull requests
  # from all authors.
  EXCLUDED_AUTHORS: ""

jobs:
  poll-pull-requests:
    # Poll on schedule, or on manual dispatch without pull request numbers
    # Do not automatically poll when the workflow's repository is a fork
    if: ${{ (github.event_name == 'schedule' && !github.event.repository.fork) || (github.event_name == 'workflow_dispatch' && github.event.inputs.pulls == '') }}
    runs-on: ubuntu-latest
    permissions:
      actions: read
      pull-requests: read
    outputs:
      pulls: ${{ steps.get-pulls.outputs.pulls }}
    steps:
      - name: "Get open pull requests needing labels"
        id: get-pulls
        env:
          GH_TOKEN: ${{ github.token }}
          GH_REPO: ${{ github.repository }}
          WORKFLOW: ${{ github.workflow }}
        run: |
          # Scheduled polls filter by the last successful scheduled run's creation time, with 5 minutes of overlap
          # Manual polls and scheduled polls without a previous success have no date filter
          search=""
          if [ "$GITHUB_EVENT_NAME" = "schedule" ]; then
            last_run=$(gh run list --workflow "$WORKFLOW" --event schedule --status success --limit 1 --json createdAt --jq '.[0].createdAt // empty')
            if [ -n "$last_run" ]; then
              search="updated:>=$(date -u -d "$last_run - 5 minutes" +"%Y-%m-%dT%H:%M:%SZ")"
            fi
          fi

          echo "Searching open pull requests: ${search:-all}"
          pulls=$(gh pr list --state open --limit 1000 --search "$search" --json number,labels \
            --jq '[.[] | select(.labels | map(.name) | any(startswith(env.LABEL_PREFIX)) | not) | .number] | join(",")')

          echo "Pull requests needing labels: $pulls"
          echo "pulls=$pulls" >> "$GITHUB_OUTPUT"

  predict-pull-label:
    needs: poll-pull-requests
    # Run even when polling is skipped, but only when there are pull requests to label
    # Do not automatically run the workflow when the event source is a fork
    if: ${{ !cancelled() && (github.event_name == 'workflow_dispatch' || !github.event.repository.fork) && (github.event.inputs.pulls || needs.poll-pull-requests.outputs.pulls || github.event.number) }}
    runs-on: ubuntu-latest
    permissions:
      issues: write
      pull-requests: write
    steps:
      - name: "Restore pulls model from cache"
        id: restore-model
        uses: dotnet/issue-labeler/restore@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          type: pulls
          fail-on-cache-miss: ${{ !fromJSON(env.ALLOW_FAILURE) }}
          # The restore action only enforces fail-on-cache-miss when quiet is not 'true'
          quiet: ${{ fromJSON(env.ALLOW_FAILURE) }}
          cache_key: ${{ github.event.inputs.cache_key || 'ACTIVE' }}

      - name: "Predict pull labels"
        id: prediction
        if: ${{ steps.restore-model.outputs.cache-hit == 'true' }}
        uses: dotnet/issue-labeler/predict@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          pulls: ${{ github.event.inputs.pulls || needs.poll-pull-requests.outputs.pulls || github.event.number }}
          label_prefix: ${{ env.LABEL_PREFIX }}
          threshold: ${{ env.THRESHOLD }}
          default_label: ${{ env.DEFAULT_LABEL }}
          dry_run: ${{ github.event_name == 'workflow_dispatch' && github.event.inputs.dry_run || 'false' }}
          max_labels: ${{ env.MAX_LABELS }}
          excluded_authors: ${{ env.EXCLUDED_AUTHORS }}
        env:
          GITHUB_TOKEN: ${{ github.token }}
        continue-on-error: ${{ fromJSON(env.ALLOW_FAILURE) }}
```

### `/.github/workflows/labeler-predict-discussions.yml`

Predict labels for discussions as they are created in the repository. This workflow can also be triggered manually to perform labeling in bulk using ranges of discussion numbers.

This workflow is **opt-in**: only add it if the repository has GitHub Discussions enabled, has trained a discussions model via `labeler-train.yml`, and has promoted that model into `ACTIVE` via `labeler-promote.yml`.

Configuration changes to be made to the reference example:

1. `env: LABEL_PREFIX`: Change the value to match the area label naming convention for the repository. The prefix must end in something other than a letter or number.
2. `env: DEFAULT_LABEL`: Update the value or remove the line if the repository does not use a default label when no area can be predicted.
3. `env: EXCLUDED_AUTHORS`: Optionally set a comma-separated list of author logins (e.g., bots or service accounts) whose discussions should not have labels predicted.

> [!NOTE]
> Discussions reuse the issues prediction pipeline. The `INPUT_ISSUES_MODEL` env variable on the `predict` step overrides the model path the predictor reads, pointing it at `labeler-cache/discussions-model.zip` (which the `restore` step populates when `type: discussions` is requested). Both `discussions: write` and `issues: write` permissions are required.

```yml
# Predict labels for Discussions using a trained model
name: "Labeler: Predict (Discussions)"

on:
  # Only automatically predict area labels when discussions are first created
  discussion:
    types: [created]

  # Allow dispatching the workflow via the Actions UI, specifying ranges of numbers
  workflow_dispatch:
    inputs:
      discussions:
        description: "Discussion Numbers (comma-separated list of ranges)."
        required: true
      dry_run:
        description: "Run in dry-run mode for manual dispatches. Defaults to 'false'."
        required: false
        type: boolean
        default: false
      cache_key:
        description: "The cache key suffix to use for restoring the model. Defaults to 'ACTIVE'."
        required: true
        default: "ACTIVE"

permissions: {}

env:
  # When triggered automatically by the 'discussion: created' event, allow per-prediction
  # failures to be tolerated so the workflow does not appear red on the Actions list.
  # When triggered manually via workflow_dispatch (typically for bulk labeling), do
  # not tolerate failures so the operator can see and address them.
  ALLOW_FAILURE: ${{ github.event_name != 'workflow_dispatch' }}

  LABEL_PREFIX: "area-"
  THRESHOLD: ${{ vars.ISSUE_LABELER_PREDICTION_THRESHOLD_DISCUSSIONS || vars.ISSUE_LABELER_PREDICTION_THRESHOLD || '0.15' }}
  DEFAULT_LABEL: "needs-area-label"
  MAX_LABELS: ${{ vars.ISSUE_LABELER_MAX_LABELS_DISCUSSIONS || vars.ISSUE_LABELER_MAX_LABELS || '1' }}

  # Comma-separated list of authors to skip when predicting. Useful for
  # excluding bots or service accounts. Leave empty to label discussions
  # from all authors.
  EXCLUDED_AUTHORS: ""

jobs:
  predict-discussion-label:
    # Do not automatically run the workflow when the event source is a fork
    if: ${{ github.event_name == 'workflow_dispatch' || !github.event.repository.fork }}
    runs-on: ubuntu-latest
    permissions:
      discussions: write
      issues: write
    steps:
      - name: "Restore discussions model from cache"
        id: restore-model
        uses: dotnet/issue-labeler/restore@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          type: discussions
          fail-on-cache-miss: ${{ !fromJSON(env.ALLOW_FAILURE) }}
          quiet: true
          cache_key: ${{ github.event.inputs.cache_key || 'ACTIVE' }}

      - name: "Predict discussion labels"
        if: ${{ steps.restore-model.outputs.cache-hit == 'true' }}
        uses: dotnet/issue-labeler/predict@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          discussions: ${{ github.event.inputs.discussions || github.event.discussion.number }}
          label_prefix: ${{ env.LABEL_PREFIX }}
          threshold: ${{ env.THRESHOLD }}
          default_label: ${{ env.DEFAULT_LABEL }}
          dry_run: ${{ github.event_name == 'workflow_dispatch' && github.event.inputs.dry_run || 'false' }}
          max_labels: ${{ env.MAX_LABELS }}
          excluded_authors: ${{ env.EXCLUDED_AUTHORS }}
        env:
          GITHUB_TOKEN: ${{ github.token }}
          INPUT_ISSUES_MODEL: labeler-cache/discussions-model.zip
        continue-on-error: ${{ fromJSON(env.ALLOW_FAILURE) }}
```

### `/.github/workflows/labeler-cache-retention.yml`

Restores the prediction models from cache, failing if any of the cache entries is missing. This workflow should be called on a daily cron schedule.

Configuration changes to be made to the reference example:

1. `cron`: Change the minute and/or hour values (and the comment) to an arbitrary time. Each onboarding repository should pick a different time so scheduled runs are spread across the day (this is recommended by GitHub).
2. `matrix.type`: Remove `"discussions"` from the matrix if the repository does not use the discussions workflow.

```yml
# Regularly restore the prediction models from cache to prevent cache eviction
name: "Labeler: Cache Retention"

# For more information about GitHub's action cache limits and eviction policy, see:
# https://docs.github.com/actions/writing-workflows/choosing-what-your-workflow-does/caching-dependencies-to-speed-up-workflows#usage-limits-and-eviction-policy

on:
  schedule:
    - cron: "36 4 * * *" # 4:36 every day (arbitrary time daily — change this!)

  workflow_dispatch:
    inputs:
      cache_key:
        description: "The cache key suffix to use for restoring the model from cache. Defaults to 'ACTIVE'."
        required: true
        default: "ACTIVE"

permissions: {}

env:
  CACHE_KEY: ${{ github.event.inputs.cache_key || 'ACTIVE' }}

jobs:
  restore-cache:
    # Do not automatically run the workflow when the event source is a fork
    if: ${{ github.event_name == 'workflow_dispatch' || !github.event.repository.fork }}
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        type: ["issues", "pulls", "discussions"]
    steps:
      - uses: dotnet/issue-labeler/restore@98f1d9b85686147ffdc155547cdd3469546c4e26 # v2.1.0
        with:
          type: ${{ matrix.type }}
          cache_key: ${{ env.CACHE_KEY }}
          fail-on-cache-miss: true
```

## Training the models

To train the issue, discussion, and pull models, navigate to the Actions page for the repository and select **Labeler: Training** in the list of workflows on the left.

A blue banner will be displayed indicating, "This workflow has a `workflow_dispatch` event trigger." Click **Run workflow**. Leaving all of the inputs on their defaults will conduct the entire download/train/test process for all enabled types.

Click the **Run workflow** button to start the training process. Progress can be monitored from the workflow run's details page.

Once the workflow completes, the result will be the trained models saved into the GitHub Action Cache using a 'staged' cache key suffix. There will also be data files saved into the GitHub Action Cache, also using the 'staged' cache key suffix.

> [!NOTE]
> If a repository has very few labeled issues, discussions, or pull requests, the corresponding train and test jobs will be skipped (with a note in the workflow summary) instead of failing the run. The trainer requires at least **10 rows** in a downloaded TSV before it will train a model. The other types will still complete normally.

### Reviewing the test results

Within the workflow run's summary, results from the download, train, and test steps will be presented as those jobs complete for each type. The test summaries show data capturing the prediction accuracy against existing data in the repository, with notes about whether the results are considered favorable.

The results show:

* **Matches**: The predicted label matches the existing label, including when no prediction is made and there is no existing label. Correct prediction.
* **Mismatches**: The predicted label does not match the existing label. Incorrect prediction.
* **No Prediction**: No prediction was made, but the existing item had a label. Incorrect prediction.
* **No Existing Label**: A prediction was made, but there was no existing label. Incorrect prediction.

If the **Matches** percentage is **at least 65%** and the **Mismatches** percentage is **less than 15%**, the model testing is considered favorable.

> [!NOTE]
> The in-action job summary currently displays the mismatch tip as "less than 10%" while the code condition uses 15%. The favorable/unfavorable color coding in the summary is driven by the 15% condition; the displayed tip text is an upstream wording discrepancy.

If your repository's results are less favorable than 65% Matches, it is recommended you review your existing issues, discussions, and pulls labels to ensure they are labeled accurately. After refining labels, the **Labeler: Training** workflow can be re-run to review the new results.

When re-running training, either delete the existing 'staged' entries from GitHub's Action Cache, or use a new cache key on the subsequent runs. If retraining is run while conflicting cache entries exist, the job summary will provide guidance.

## Promoting the models

Once models are trained with favorable results, they can be promoted into the **ACTIVE** cache entries to be consumed by the prediction workflows. From the Actions page, select **Labeler: Promotion** in the list of workflows on the left.

A blue banner will be displayed indicating, "This workflow has a `workflow_dispatch` event trigger." Click **Run workflow**. The checkboxes for **Issues: Promote Model**, **Pulls: Promote Model**, and **Discussions: Promote Model** are disabled by default. Check the boxes for each type that should be promoted and click **Run workflow**; the models trained and staged above will be promoted into immediate use by the prediction workflows.

The promotion workflow offers the ability to create a backup of any existing 'ACTIVE' models. If needed, the promotion workflow can promote from the 'backup' key suffix back into 'ACTIVE'.

## Cache retention

The cache retention workflow that was added is configured to run on a daily schedule, ensuring that the trained models are restored from cache at least once daily to prevent cache evictions after 7 days of no use.

It is recommended to manually run the cache retention workflow after onboarding to test the workflow in your repository.

From the Actions page, select **Labeler: Cache Retention** from the list of workflows on the left. Choose **Run workflow** and click the **Run workflow** button.

## Predict issue, pull, and discussion labels

The **Labeler: Predict (Issues)**, **Labeler: Predict (Pulls)**, and **Labeler: Predict (Discussions)** workflows can be invoked manually through GitHub's Actions page, and they will also run automatically when new issues are opened, pull requests are opened, and discussions are created (respectively).

When running manually, a comma-separated list of number ranges must be entered (the field is required by each workflow's manual dispatch input). After onboarding, if there are issues, pulls, or discussions that have not already been labeled, these workflows can be run with bulk ranges to fill in those gaps and test the results of the Issue Labeler over new items. Set the **dry_run** input to `true` to see what would be predicted without applying labels.

When running bulk prediction jobs, be aware that GitHub's API Rate Limit will apply and cause requests for downloading items and updating labels to fail. This may cause the job to fail or be delayed while a back-off retry strategy is applied. Expect to be able to process about 2000 items per hour before the rate limit is reached.
