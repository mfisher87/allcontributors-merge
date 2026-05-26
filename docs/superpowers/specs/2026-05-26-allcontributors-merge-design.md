# allcontributors-merge Design Spec

## Overview

A GitHub Action (Python) that scans every repo in a GitHub org for standard
`.all-contributorsrc` files, deep-merges them into a single unified
`.all-contributorsrc`, and commits the result to the repo where the action runs.
This allows an org to recognize all contributors across all repositories in one
place (e.g., a website repo).

## Action Interface

### `action.yml`

- **Type:** Composite action
- **Setup:** `actions/setup-python` + `uv sync`
- **Entrypoint:** `python -m allcontributors_merge`

### Inputs

| Name             | Required | Default                  | Description                          |
|------------------|----------|--------------------------|--------------------------------------|
| `org`            | yes      | —                        | GitHub org to scan                   |
| `output_path`    | no       | `.all-contributorsrc`    | Where to write the merged file       |
| `commit_message` | no       | `chore: update merged contributors` | Commit message for the update |

### Authentication

Uses the default `GITHUB_TOKEN` (passed via env). Sufficient for reading public
repos and committing to the action's own repo.

### Triggers

Designed to be run on a cron schedule and via `workflow_dispatch` (manual). The
calling workflow configures this — the action itself is trigger-agnostic.

## Project Structure

```
allcontributors-merge/
├── action.yml
├── pyproject.toml
├── src/
│   └── allcontributors_merge/
│       ├── __init__.py
│       ├── scanner.py
│       ├── fetcher.py
│       ├── merger.py
│       ├── committer.py
│       └── main.py
├── tests/
│   ├── test_scanner.py
│   ├── test_fetcher.py
│   └── test_merger.py
└── .github/
    └── workflows/
        └── ci.yml
```

## Module Responsibilities

### Pipeline

`scanner → fetcher → merger → committer`

### scanner.py

- Takes an org name and an optional GitHub token (for rate limits).
- Calls `GET /orgs/{org}/repos` with pagination, collecting all public repos.
- Returns a list of repo names (strings).

### fetcher.py

- Takes a list of repo names and the org name.
- For each repo, calls `GET /repos/{org}/{repo}/contents/.all-contributorsrc`.
- GitHub returns file content base64-encoded; decode and parse as JSON.
- Repos without the file (404) are skipped silently.
- Returns a list of parsed `.all-contributorsrc` dicts.
- Logs which repos were skipped (no config) and which were fetched.

### merger.py

- Takes a list of `.all-contributorsrc` dicts.
- Deduplicates contributors and merges their contribution types.
- Returns a single merged `.all-contributorsrc` dict.

See "Merging Logic" below for details.

### committer.py

- Takes the merged dict and an output path.
- Writes formatted JSON to the output path.
- Runs `git add` + `git diff --cached --quiet` to check for changes.
- If changes exist, commits with the configured message using the GitHub Actions
  bot identity (`github-actions[bot]`).
- If no changes, logs "no changes" and exits cleanly.

### main.py

- Reads inputs from environment variables (`INPUT_ORG`, `INPUT_OUTPUT_PATH`,
  `INPUT_COMMIT_MESSAGE`, `GITHUB_TOKEN`).
- Calls each module in sequence.
- Logs progress to stdout.

## Merging Logic

### Input format

Each `.all-contributorsrc` follows the standard allcontributors schema:

```json
{
  "projectName": "some-repo",
  "projectOwner": "myorg",
  "repoType": "github",
  "repoHost": "https://github.com",
  "files": ["README.md"],
  "imageSize": 100,
  "commit": true,
  "commitConvention": "none",
  "contributors": [
    {
      "login": "octocat",
      "name": "The Octocat",
      "avatar_url": "https://avatars.githubusercontent.com/u/583231",
      "profile": "https://github.com/octocat",
      "contributions": ["code", "doc"]
    }
  ],
  "contributorsPerLine": 7
}
```

### What gets merged

Only the `contributors` array is merged across repos. All other top-level fields
describe the target repo and are set to defaults.

### Deduplication key

1. Primary: `login` (lowercased)
2. Fallback (if `login` is absent or empty): `profile` URL
3. If neither `login` nor `profile` is present: fail with an error identifying
   the repo and the contributor entry

### Merge rules for duplicate contributors

- `name`: keep whichever is non-empty, preferring the first seen
- `avatar_url`: keep whichever is non-empty, preferring the first seen
- `profile`: keep whichever is non-empty, preferring the first seen
- `contributions`: union of both lists, deduplicated, sorted alphabetically

### Output sorting

Contributors in the final output are sorted by `login` (lowercased) for
deterministic diffs.

### Output top-level fields

```json
{
  "projectName": "<INPUT_ORG or repo name>",
  "projectOwner": "<INPUT_ORG>",
  "repoType": "github",
  "repoHost": "https://github.com",
  "files": ["README.md"],
  "imageSize": 100,
  "commit": false,
  "commitConvention": "none",
  "contributors": [],
  "contributorsPerLine": 7
}
```

`"commit": false` because the merged file is for display only — the
allcontributors bot should not act on it.

`badgeCount` is not included in the output; allcontributors does not require it.

## Error Handling

### API errors

- **Rate limiting (HTTP 429):** Log a warning with reset time and fail the
  action. The next scheduled run will pick it up.
- **Network errors / 5xx:** Fail the action with a clear error message.
- **404 on `.all-contributorsrc`:** Expected — skip the repo, log it.

### Malformed configs

- **Invalid JSON:** Fail the action with an error identifying the repo.
- **Valid JSON but missing/invalid `contributors` field:** Fail the action with
  an error identifying the repo.

### No contributors found

If zero repos have a valid config, or all contributors lists are empty: write a
valid `.all-contributorsrc` with an empty `contributors` array. Do not fail.

### Committing

- If merged output is identical to what's on disk: skip the commit, log
  "no changes", exit 0.
- Git identity: `github-actions[bot]` /
  `github-actions[bot]@users.noreply.github.com`.

## Testing

### What to test

- **merger.py** — pure logic, heavily tested:
  - Deduplication by login
  - Deduplication by profile URL fallback
  - Contribution type merging and dedup
  - Sorting stability
  - Edge cases: missing login, missing profile, empty contributors, single repo
- **scanner.py** — tested against recorded HTTP responses
- **fetcher.py** — tested against recorded HTTP responses, including 404 skips
  and malformed JSON failures

### What not to test

- **committer.py** — thin wrapper around git commands, not worth the test
  infrastructure

### Test tooling

- `pytest` with `@pytest.mark.parametrize`
- `respx` for mocking `httpx` HTTP responses

## Dependencies

- `httpx` — HTTP client for GitHub API
- `respx` — dev dependency for HTTP mocking in tests
- `pytest` — dev dependency for testing

## Future Considerations (not in scope)

- Per-repo attribution (recording which repo each contributor contributed to)
- Configurable merge strategy
- Opening a PR instead of direct commit
- GitHub marketplace publishing
