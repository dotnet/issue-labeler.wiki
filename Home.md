The Issue Labeler comprises several GitHub Actions and backing applications that orchestrate the process of training a repository's model, testing the model against existing data, and automatically predicting labels for issues and PRs.

## Download

**Download GitHub issues, discussions, or pull requests and cache the data.** This action downloads data from GitHub and creates tab-separated (.tsv) data files to be consumed by the **Train** action.

```yml
uses: dotnet/issue-labeler/download@{commit-sha}
```

### Inputs

* `type` **(required)**: The type of data to download. Must be one of 'issues', 'discussions', or 'pulls'.
* `label_prefix` **(required)**: The label prefix to be used for model training. Must end in a non-alphanumeric character.
* `excluded_authors`: Comma-separated list of authors to exclude.
* `limit`: Max number of items to download (newest items are used). Defaults to the max number of pages times the page size.
* `page_size`: Number of items per page in GitHub API requests. Defaults to 100 for issues, 25 for pull requests.
* `page_limit`: Maximum number of pages to retrieve. Defaults to 1000 for issues, 4000 for pull requests.
* `retries`: Comma-separated list of retry delays in seconds. Defaults to '30,30,300,300,3000,3000'.
* `repository`: The org/repo to download data from. Defaults to current repository.
* `cache_key`: The cache key suffix to use for saving data. Defaults to 'staged'.

## Train

**Train the Issues, Discussions, or Pull Requests model for label prediction.** This action loads the tab-separated issue, discussion, and pull request data from the **Download** action, and trains ML.NET models over the data to prepare for making label predictions. Discussions reuse the issues training pipeline and schema, but the resulting model is written to a dedicated `discussions-model.zip` cache entry.

```yml
uses: dotnet/issue-labeler/train@{commit-sha}
```

### Inputs

* `type` **(required)**: The model to train. Must be one of 'issues', 'discussions', or 'pulls'.
* `data_cache_key`: The cache key suffix to use for the downloaded data. Defaults to 'staged'.
* `model_cache_key`: The cache key suffix to use for the trained model. Defaults to 'staged'.

## Test

**Test predictions against the Issues, Discussions, and/or Pull Requests model by downloading data and comparing predictions against existing labels.**

```yml
uses: dotnet/issue-labeler/test@{commit-sha}
```

### Inputs

* `type` **(required)**: The model to test. Must be one of 'issues', 'discussions', or 'pulls'. Discussions use the issues model path.
* `label_prefix` **(required)**: The label prefix to use for model training. Must end with a non-alphanumeric character.
* `threshold` **(required)**: The minimum confidence score for a label prediction. Must be a number between 0.00 and 1.00. The recommended value is 0.40.
* `excluded_authors`: A comma-separated list of authors to exclude.
* `limit`: The maximum number of items to download. The newest items are downloaded.
* `page_size`: The number of items per page in GitHub API requests. Defaults to 100 for Issues and 25 for Pull Requests.
* `page_limit`: The maximum number of pages to retrieve. Defaults to 1000 for Issues and 4000 for Pull Requests.
* `retries`: A comma-separated list of retry delays in seconds. Defaults to '30,30,300,300,3000,3000'.
* `cache_key`: The cache key suffix to use for saving data. Defaults to 'staged'.
* `repository`: The org/repo to download data from. Defaults to the current repository.
* `verbose`: Enable verbose output.

## Promote

**Promote a model from staging to 'ACTIVE', backing up the currently 'ACTIVE' model.**

```yml
uses: dotnet/issue-labeler/promote@{commit-sha}
```

### Inputs

* `type` **(required)**: The model to promote. Must be 'issues', 'pulls', or 'discussions'.
* `staged_key`: The suffix for the staged cache entry to promote. Defaults to 'staged'.
* `backup_key`: The suffix for the backup cache entry. Defaults to 'backup'.

## Restore

**Restore a model from cache for label prediction or cache retention.**

```yml
uses: dotnet/issue-labeler/restore@{commit-sha}
```

### Inputs

* `type` **(required)**: The model to restore. Must be one of 'issues', 'discussions', or 'pulls'. Each type restores its own cached model file.
* `cache_key` **(required)**: The cache key suffix to use for loading the model. Defaults to 'ACTIVE'.
* `fail-on-cache-miss`: Set to 'true' to fail the job if the model cannot be restored from cache. Defaults to 'false'.
* `quiet`: Set to 'true' to suppress output into the GitHub action summary. Defaults to 'false'.

### Outputs

* `cache-hit`: A string value ('true' or 'false') indicating whether the model was successfully restored from cache.

## Predict

**Predict labels for Issues, Pull Requests, and Discussions using models already restored from cache.** This action uses a Docker Container Image published to the GitHub Container Registry to run the predictor app and apply labels automatically, quickly, and securely.

```yml
uses: dotnet/issue-labeler/predict@{commit-sha}
```

### Inputs

At least one of `issues`, `pulls`, or `discussions` must be provided.

* `issues`: Issue Numbers (comma-separated list of ranges).
* `pulls`: Pull Request Numbers (comma-separated list of ranges).
* `discussions`: Discussion Numbers (comma-separated list of ranges). Uses the issues model for prediction (the discussions model is restored to the issues model path, or `INPUT_ISSUES_MODEL` can be set to override the path).
* `label_prefix`: The label prefix used for prediction. Must end with a non-alphanumeric character. Defaults to 'area-'.
* `threshold`: The minimum confidence score for a label prediction, as a decimal between 0.00 and 1.00. Defaults to 0.40.
* `default_label`: The default label to apply if no prediction meets the threshold. Leave blank for no default label.
* `max_labels`: Maximum number of labels to apply when multiple predictions meet the threshold. Must be a positive integer between 1 and 10. Defaults to 1.
* `excluded_authors`: Comma-separated list of authors to exclude. Defaults to none.
* `retries`: Comma-separated list of retry delays in seconds. Defaults to '30,30,300,300,3000,3000'.
* `dry_run`: Run in dry-run mode, outputting predictions without applying labels.
* `test`: **Deprecated** alias for `dry_run`. Use `dry_run` instead.
* `verbose`: Enable verbose output.
