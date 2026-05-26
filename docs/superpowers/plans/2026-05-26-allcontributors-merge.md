# allcontributors-merge Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Do NOT make git commits — flag natural commit points instead.

**Goal:** Build a GitHub Action that merges `.all-contributorsrc` files from every repo in a GitHub org into one unified file.

**Architecture:** Four-module pipeline (`scanner → fetcher → merger → committer`) packaged as a composite GitHub Action. Each module has a single responsibility and well-defined interface. TDD for scanner, fetcher, and merger.

**Tech Stack:** Python 3.12, httpx, pytest, respx, uv, GitHub Actions (composite)

**Spec:** `docs/superpowers/specs/2026-05-26-allcontributors-merge-design.md`

---

## File Structure

| File | Responsibility |
|------|---------------|
| `pyproject.toml` | Project config, dependencies, build system |
| `src/allcontributors_merge/__init__.py` | Package marker (empty) |
| `src/allcontributors_merge/__main__.py` | `python -m` entrypoint |
| `src/allcontributors_merge/merger.py` | Deduplicate and merge contributor lists |
| `src/allcontributors_merge/scanner.py` | List all repos in a GitHub org |
| `src/allcontributors_merge/fetcher.py` | Fetch `.all-contributorsrc` from each repo |
| `src/allcontributors_merge/committer.py` | Write merged file and git commit |
| `src/allcontributors_merge/main.py` | Orchestrate the pipeline |
| `tests/test_merger.py` | Merger unit tests |
| `tests/test_scanner.py` | Scanner tests with mocked HTTP |
| `tests/test_fetcher.py` | Fetcher tests with mocked HTTP |
| `action.yml` | GitHub Action metadata |
| `.github/workflows/ci.yml` | CI workflow |

---

### Task 1: Project Scaffolding

**Files:**
- Create: `pyproject.toml`
- Create: `src/allcontributors_merge/__init__.py`
- Create: `src/allcontributors_merge/__main__.py`

- [ ] **Step 1: Create `pyproject.toml`**

```toml
[project]
name = "allcontributors-merge"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = ["httpx"]

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/allcontributors_merge"]

[tool.pytest.ini_options]
testpaths = ["tests"]

[dependency-groups]
dev = ["pytest", "respx"]
```

- [ ] **Step 2: Create empty `src/allcontributors_merge/__init__.py`**

Empty file.

- [ ] **Step 3: Create placeholder `src/allcontributors_merge/__main__.py`**

```python
from allcontributors_merge.main import main

main()
```

This will fail until `main.py` exists — that's expected.

- [ ] **Step 4: Run `uv sync`**

Run: `uv sync`

Expected: lockfile created, dependencies installed.

---

### Task 2: Merger — Tests

**Files:**
- Create: `tests/test_merger.py`

The merger is the core logic. Write all tests first, then implement.

- [ ] **Step 1: Write `tests/test_merger.py`**

```python
import pytest

from allcontributors_merge.merger import MergeError, merge_contributors


class TestMergeContributorDedup:
    """Deduplication by login (case-insensitive) with profile URL fallback."""

    @pytest.mark.parametrize(
        ("login_a", "login_b", "expected_count"),
        [
            ("alice", "alice", 1),
            ("Alice", "alice", 1),
            ("alice", "ALICE", 1),
            ("alice", "bob", 2),
        ],
    )
    def test_dedup_by_login(
        self, login_a: str, login_b: str, expected_count: int
    ) -> None:
        configs = [
            {
                "projectName": "repo-a",
                "contributors": [
                    {"login": login_a, "name": "A", "contributions": ["code"]},
                ],
            },
            {
                "projectName": "repo-b",
                "contributors": [
                    {"login": login_b, "name": "B", "contributions": ["doc"]},
                ],
            },
        ]
        result = merge_contributors(configs, org="myorg")
        assert len(result["contributors"]) == expected_count

    def test_dedup_by_profile_when_no_login(self) -> None:
        configs = [
            {
                "projectName": "repo-a",
                "contributors": [
                    {
                        "profile": "https://example.com/alice",
                        "name": "Alice",
                        "contributions": ["code"],
                    },
                ],
            },
            {
                "projectName": "repo-b",
                "contributors": [
                    {
                        "profile": "https://example.com/alice",
                        "name": "Alice",
                        "contributions": ["doc"],
                    },
                ],
            },
        ]
        result = merge_contributors(configs, org="myorg")
        assert len(result["contributors"]) == 1
        assert result["contributors"][0]["contributions"] == ["code", "doc"]

    def test_no_login_no_profile_raises(self) -> None:
        configs = [
            {
                "projectName": "repo-a",
                "contributors": [
                    {"name": "Ghost", "contributions": ["code"]},
                ],
            },
        ]
        with pytest.raises(MergeError, match="neither 'login' nor 'profile'"):
            merge_contributors(configs, org="myorg")


class TestMergeContributorFields:
    """Merging behavior for contributor fields when deduplicating."""

    @pytest.mark.parametrize(
        ("field", "first_value", "second_value", "expected"),
        [
            ("name", "Alice A", "Alice B", "Alice A"),
            ("name", "", "Alice B", "Alice B"),
            ("avatar_url", "https://a.png", "https://b.png", "https://a.png"),
            ("avatar_url", "", "https://b.png", "https://b.png"),
            ("profile", "https://a.com", "https://b.com", "https://a.com"),
            ("profile", "", "https://b.com", "https://b.com"),
        ],
    )
    def test_first_seen_non_empty_value_wins(
        self, field: str, first_value: str, second_value: str, expected: str
    ) -> None:
        configs = [
            {
                "projectName": "repo-a",
                "contributors": [
                    {"login": "alice", field: first_value, "contributions": ["code"]},
                ],
            },
            {
                "projectName": "repo-b",
                "contributors": [
                    {"login": "alice", field: second_value, "contributions": ["doc"]},
                ],
            },
        ]
        result = merge_contributors(configs, org="myorg")
        assert result["contributors"][0][field] == expected


class TestMergeContributions:
    """Contribution type merging and deduplication."""

    @pytest.mark.parametrize(
        ("contributions_a", "contributions_b", "expected"),
        [
            (["code"], ["doc"], ["code", "doc"]),
            (["code", "doc"], ["doc", "test"], ["code", "doc", "test"]),
            (["code"], ["code"], ["code"]),
            (["doc", "code"], ["test"], ["code", "doc", "test"]),
        ],
    )
    def test_contributions_are_unioned_and_sorted(
        self,
        contributions_a: list[str],
        contributions_b: list[str],
        expected: list[str],
    ) -> None:
        configs = [
            {
                "projectName": "repo-a",
                "contributors": [
                    {"login": "alice", "contributions": contributions_a},
                ],
            },
            {
                "projectName": "repo-b",
                "contributors": [
                    {"login": "alice", "contributions": contributions_b},
                ],
            },
        ]
        result = merge_contributors(configs, org="myorg")
        assert result["contributors"][0]["contributions"] == expected


class TestMergeOutput:
    """Output structure and sorting."""

    def test_contributors_sorted_by_login(self) -> None:
        configs = [
            {
                "projectName": "repo-a",
                "contributors": [
                    {"login": "charlie", "contributions": ["code"]},
                    {"login": "alice", "contributions": ["code"]},
                    {"login": "bob", "contributions": ["code"]},
                ],
            },
        ]
        result = merge_contributors(configs, org="myorg")
        logins = [c["login"] for c in result["contributors"]]
        assert logins == ["alice", "bob", "charlie"]

    def test_top_level_fields(self) -> None:
        result = merge_contributors([], org="myorg")
        assert result["projectName"] == "myorg"
        assert result["projectOwner"] == "myorg"
        assert result["repoType"] == "github"
        assert result["repoHost"] == "https://github.com"
        assert result["commit"] is False
        assert result["contributorsPerLine"] == 7

    def test_empty_configs_produces_empty_contributors(self) -> None:
        result = merge_contributors([], org="myorg")
        assert result["contributors"] == []

    def test_empty_contributors_list(self) -> None:
        configs = [{"projectName": "repo-a", "contributors": []}]
        result = merge_contributors(configs, org="myorg")
        assert result["contributors"] == []
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `uv run pytest tests/test_merger.py -v`

Expected: ImportError — `merger.py` does not exist yet.

---

### Task 3: Merger — Implementation

**Files:**
- Create: `src/allcontributors_merge/merger.py`

- [ ] **Step 1: Write `src/allcontributors_merge/merger.py`**

```python
from typing import Any


AllContributorsConfig = dict[str, Any]


class MergeError(Exception):
    pass


def _dedup_key(contributor: dict[str, Any], *, repo_name: str) -> str:
    login = contributor.get("login", "")
    if login:
        return login.lower()

    profile = contributor.get("profile", "")
    if profile:
        return profile

    raise MergeError(
        f"Contributor in repo '{repo_name}' has neither 'login' nor 'profile': "
        f"{contributor}"
    )


def _merge_two_contributors(
    existing: dict[str, Any], new: dict[str, Any]
) -> dict[str, Any]:
    merged = dict(existing)
    for field in ("name", "avatar_url", "profile"):
        if not merged.get(field) and new.get(field):
            merged[field] = new[field]

    existing_contributions = set(merged.get("contributions", []))
    new_contributions = set(new.get("contributions", []))
    merged["contributions"] = sorted(existing_contributions | new_contributions)
    return merged


def merge_contributors(
    configs: list[AllContributorsConfig], *, org: str
) -> AllContributorsConfig:
    contributors_by_key: dict[str, dict[str, Any]] = {}

    for config in configs:
        repo_name = config.get("projectName", "<unknown>")
        for contributor in config.get("contributors", []):
            key = _dedup_key(contributor, repo_name=repo_name)
            if key in contributors_by_key:
                contributors_by_key[key] = _merge_two_contributors(
                    contributors_by_key[key], contributor
                )
            else:
                entry = dict(contributor)
                entry["contributions"] = sorted(contributor.get("contributions", []))
                contributors_by_key[key] = entry

    sorted_contributors = sorted(
        contributors_by_key.values(),
        key=lambda c: (c.get("login", "") or c.get("profile", "")).lower(),
    )

    return {
        "projectName": org,
        "projectOwner": org,
        "repoType": "github",
        "repoHost": "https://github.com",
        "files": ["README.md"],
        "imageSize": 100,
        "commit": False,
        "commitConvention": "none",
        "contributors": sorted_contributors,
        "contributorsPerLine": 7,
    }
```

- [ ] **Step 2: Run tests to verify they pass**

Run: `uv run pytest tests/test_merger.py -v`

Expected: All tests PASS.

---

### Task 4: Scanner — Tests

**Files:**
- Create: `tests/test_scanner.py`

- [ ] **Step 1: Write `tests/test_scanner.py`**

```python
import httpx
import pytest
import respx

from allcontributors_merge.scanner import scan_org_repos


class TestScanOrgRepos:
    @respx.mock
    def test_returns_sorted_repo_names(self) -> None:
        respx.get("https://api.github.com/orgs/myorg/repos").mock(
            return_value=httpx.Response(
                200,
                json=[{"name": "repo-b"}, {"name": "repo-a"}],
            )
        )
        assert scan_org_repos(org="myorg") == ["repo-a", "repo-b"]

    @respx.mock
    def test_paginates_until_incomplete_page(self) -> None:
        def handle_request(request: httpx.Request) -> httpx.Response:
            page = request.url.params.get("page", "1")
            if page == "1":
                return httpx.Response(
                    200, json=[{"name": f"repo-{i}"} for i in range(100)]
                )
            return httpx.Response(200, json=[{"name": "repo-100"}])

        respx.get("https://api.github.com/orgs/myorg/repos").mock(
            side_effect=handle_request
        )
        result = scan_org_repos(org="myorg")
        assert len(result) == 101

    @respx.mock
    def test_empty_org(self) -> None:
        respx.get("https://api.github.com/orgs/myorg/repos").mock(
            return_value=httpx.Response(200, json=[])
        )
        assert scan_org_repos(org="myorg") == []

    @respx.mock
    def test_passes_token_in_authorization_header(self) -> None:
        route = respx.get("https://api.github.com/orgs/myorg/repos").mock(
            return_value=httpx.Response(200, json=[])
        )
        scan_org_repos(org="myorg", token="ghp_test123")
        assert route.calls[0].request.headers["authorization"] == "Bearer ghp_test123"

    @respx.mock
    def test_raises_on_api_error(self) -> None:
        respx.get("https://api.github.com/orgs/myorg/repos").mock(
            return_value=httpx.Response(500)
        )
        with pytest.raises(httpx.HTTPStatusError):
            scan_org_repos(org="myorg")
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `uv run pytest tests/test_scanner.py -v`

Expected: ImportError — `scanner.py` does not exist yet.

---

### Task 5: Scanner — Implementation

**Files:**
- Create: `src/allcontributors_merge/scanner.py`

- [ ] **Step 1: Write `src/allcontributors_merge/scanner.py`**

```python
import logging

import httpx


logger = logging.getLogger(__name__)

GITHUB_API_BASE = "https://api.github.com"
REPOS_PER_PAGE = 100


def scan_org_repos(*, org: str, token: str | None = None) -> list[str]:
    headers: dict[str, str] = {"Accept": "application/vnd.github+json"}
    if token:
        headers["Authorization"] = f"Bearer {token}"

    repos: list[str] = []
    page = 1

    with httpx.Client(headers=headers) as client:
        while True:
            response = client.get(
                f"{GITHUB_API_BASE}/orgs/{org}/repos",
                params={"per_page": REPOS_PER_PAGE, "type": "public", "page": page},
            )
            response.raise_for_status()
            batch = response.json()
            repos.extend(repo["name"] for repo in batch)
            logger.info("Fetched page %d: %d repos", page, len(batch))
            if len(batch) < REPOS_PER_PAGE:
                break
            page += 1

    return sorted(repos)
```

- [ ] **Step 2: Run tests to verify they pass**

Run: `uv run pytest tests/test_scanner.py -v`

Expected: All tests PASS.

---

### Task 6: Fetcher — Tests

**Files:**
- Create: `tests/test_fetcher.py`

- [ ] **Step 1: Write `tests/test_fetcher.py`**

```python
import base64
import json

import httpx
import pytest
import respx

from allcontributors_merge.fetcher import InvalidContributorsConfig, fetch_configs

CONTENTS_URL = "https://api.github.com/repos/myorg/{repo}/contents/.all-contributorsrc"


def _encode_config(config: dict) -> str:
    return base64.b64encode(json.dumps(config).encode()).decode()


def _valid_config(**overrides) -> dict:
    base = {
        "projectName": "repo-a",
        "contributors": [
            {"login": "alice", "name": "Alice", "contributions": ["code"]},
        ],
    }
    base.update(overrides)
    return base


class TestFetchConfigs:
    @respx.mock
    def test_fetches_and_parses_config(self) -> None:
        config = _valid_config()
        respx.get(CONTENTS_URL.format(repo="repo-a")).mock(
            return_value=httpx.Response(
                200, json={"content": _encode_config(config)}
            )
        )
        result = fetch_configs(org="myorg", repos=["repo-a"])
        assert len(result) == 1
        assert result[0]["projectName"] == "repo-a"
        assert result[0]["contributors"][0]["login"] == "alice"

    @respx.mock
    def test_skips_repos_without_config(self) -> None:
        respx.get(CONTENTS_URL.format(repo="repo-a")).mock(
            return_value=httpx.Response(404, json={"message": "Not Found"})
        )
        result = fetch_configs(org="myorg", repos=["repo-a"])
        assert result == []

    @respx.mock
    def test_fetches_from_multiple_repos(self) -> None:
        for repo in ("repo-a", "repo-b"):
            config = _valid_config(projectName=repo)
            respx.get(CONTENTS_URL.format(repo=repo)).mock(
                return_value=httpx.Response(
                    200, json={"content": _encode_config(config)}
                )
            )
        respx.get(CONTENTS_URL.format(repo="repo-c")).mock(
            return_value=httpx.Response(404, json={"message": "Not Found"})
        )
        result = fetch_configs(org="myorg", repos=["repo-a", "repo-b", "repo-c"])
        assert len(result) == 2

    @respx.mock
    def test_raises_on_invalid_json(self) -> None:
        raw_content = base64.b64encode(b"not json {{{").decode()
        respx.get(CONTENTS_URL.format(repo="repo-a")).mock(
            return_value=httpx.Response(200, json={"content": raw_content})
        )
        with pytest.raises(InvalidContributorsConfig, match="repo-a"):
            fetch_configs(org="myorg", repos=["repo-a"])

    @respx.mock
    def test_raises_on_missing_contributors_field(self) -> None:
        config = {"projectName": "repo-a"}
        respx.get(CONTENTS_URL.format(repo="repo-a")).mock(
            return_value=httpx.Response(
                200, json={"content": _encode_config(config)}
            )
        )
        with pytest.raises(InvalidContributorsConfig, match="repo-a"):
            fetch_configs(org="myorg", repos=["repo-a"])

    @respx.mock
    def test_raises_on_contributors_not_a_list(self) -> None:
        config = {"projectName": "repo-a", "contributors": "not a list"}
        respx.get(CONTENTS_URL.format(repo="repo-a")).mock(
            return_value=httpx.Response(
                200, json={"content": _encode_config(config)}
            )
        )
        with pytest.raises(InvalidContributorsConfig, match="repo-a"):
            fetch_configs(org="myorg", repos=["repo-a"])

    @respx.mock
    def test_raises_on_api_error(self) -> None:
        respx.get(CONTENTS_URL.format(repo="repo-a")).mock(
            return_value=httpx.Response(500)
        )
        with pytest.raises(httpx.HTTPStatusError):
            fetch_configs(org="myorg", repos=["repo-a"])

    @respx.mock
    def test_passes_token_in_authorization_header(self) -> None:
        config = _valid_config()
        route = respx.get(CONTENTS_URL.format(repo="repo-a")).mock(
            return_value=httpx.Response(
                200, json={"content": _encode_config(config)}
            )
        )
        fetch_configs(org="myorg", repos=["repo-a"], token="ghp_test123")
        assert route.calls[0].request.headers["authorization"] == "Bearer ghp_test123"
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `uv run pytest tests/test_fetcher.py -v`

Expected: ImportError — `fetcher.py` does not exist yet.

---

### Task 7: Fetcher — Implementation

**Files:**
- Create: `src/allcontributors_merge/fetcher.py`

- [ ] **Step 1: Write `src/allcontributors_merge/fetcher.py`**

```python
import base64
import json
import logging
from typing import Any

import httpx


logger = logging.getLogger(__name__)

GITHUB_API_BASE = "https://api.github.com"


class InvalidContributorsConfig(Exception):
    pass


def fetch_configs(
    *, org: str, repos: list[str], token: str | None = None
) -> list[dict[str, Any]]:
    headers: dict[str, str] = {"Accept": "application/vnd.github+json"}
    if token:
        headers["Authorization"] = f"Bearer {token}"

    configs: list[dict[str, Any]] = []

    with httpx.Client(headers=headers) as client:
        for repo in repos:
            url = (
                f"{GITHUB_API_BASE}/repos/{org}/{repo}"
                f"/contents/.all-contributorsrc"
            )
            response = client.get(url)

            if response.status_code == 404:
                logger.info("No .all-contributorsrc in %s/%s, skipping", org, repo)
                continue

            response.raise_for_status()

            content_b64 = response.json()["content"]
            content = base64.b64decode(content_b64).decode("utf-8")

            try:
                config = json.loads(content)
            except json.JSONDecodeError as exc:
                raise InvalidContributorsConfig(
                    f"Invalid JSON in {org}/{repo}/.all-contributorsrc: {exc}"
                ) from exc

            if not isinstance(config.get("contributors"), list):
                raise InvalidContributorsConfig(
                    f"Missing or invalid 'contributors' field in "
                    f"{org}/{repo}/.all-contributorsrc"
                )

            logger.info("Fetched .all-contributorsrc from %s/%s", org, repo)
            configs.append(config)

    return configs
```

- [ ] **Step 2: Run tests to verify they pass**

Run: `uv run pytest tests/test_fetcher.py -v`

Expected: All tests PASS.

---

### Task 8: Committer

**Files:**
- Create: `src/allcontributors_merge/committer.py`

No tests for this module (thin git wrapper per spec).

- [ ] **Step 1: Write `src/allcontributors_merge/committer.py`**

```python
import json
import logging
import subprocess
from pathlib import Path
from typing import Any


logger = logging.getLogger(__name__)


def commit_merged_config(
    *, config: dict[str, Any], output_path: str, commit_message: str
) -> None:
    path = Path(output_path)
    path.write_text(json.dumps(config, indent=2, ensure_ascii=False) + "\n")
    logger.info("Wrote merged config to %s", path)

    subprocess.run(["git", "add", str(path)], check=True)

    diff_result = subprocess.run(["git", "diff", "--cached", "--quiet"])
    if diff_result.returncode == 0:
        logger.info("No changes to commit")
        return

    subprocess.run(
        [
            "git",
            "-c",
            "user.name=github-actions[bot]",
            "-c",
            "user.email=github-actions[bot]@users.noreply.github.com",
            "commit",
            "-m",
            commit_message,
        ],
        check=True,
    )
    logger.info("Committed: %s", commit_message)
```

---

### Task 9: Main Entrypoint

**Files:**
- Create: `src/allcontributors_merge/main.py`
- Modify: `src/allcontributors_merge/__main__.py` (already created in Task 1)

- [ ] **Step 1: Write `src/allcontributors_merge/main.py`**

```python
import logging
import os
import sys

from allcontributors_merge.committer import commit_merged_config
from allcontributors_merge.fetcher import fetch_configs
from allcontributors_merge.merger import merge_contributors
from allcontributors_merge.scanner import scan_org_repos


logger = logging.getLogger(__name__)


def main() -> None:
    logging.basicConfig(level=logging.INFO, format="%(message)s")

    org = os.environ.get("INPUT_ORG", "")
    if not org:
        logger.error("INPUT_ORG is required")
        sys.exit(1)

    output_path = os.environ.get("INPUT_OUTPUT_PATH", ".all-contributorsrc")
    commit_message = os.environ.get(
        "INPUT_COMMIT_MESSAGE", "chore: update merged contributors"
    )
    token = os.environ.get("GITHUB_TOKEN")

    logger.info("Scanning repos in org: %s", org)
    repos = scan_org_repos(org=org, token=token)
    logger.info("Found %d repos", len(repos))

    logger.info("Fetching .all-contributorsrc files...")
    configs = fetch_configs(org=org, repos=repos, token=token)
    logger.info("Found %d repos with .all-contributorsrc", len(configs))

    merged = merge_contributors(configs, org=org)
    logger.info("Merged %d unique contributors", len(merged["contributors"]))

    commit_merged_config(
        config=merged,
        output_path=output_path,
        commit_message=commit_message,
    )
```

- [ ] **Step 2: Verify `__main__.py` is correct**

`src/allcontributors_merge/__main__.py` should already contain:

```python
from allcontributors_merge.main import main

main()
```

- [ ] **Step 3: Run full test suite**

Run: `uv run pytest -v`

Expected: All tests PASS.

---

### Task 10: Action and CI

**Files:**
- Create: `action.yml`
- Create: `.github/workflows/ci.yml`

- [ ] **Step 1: Create `action.yml`**

```yaml
name: allcontributors-merge
description: Merge .all-contributorsrc files from all repos in a GitHub org

inputs:
  org:
    description: GitHub org to scan
    required: true
  output_path:
    description: Where to write the merged file
    required: false
    default: .all-contributorsrc
  commit_message:
    description: Commit message for the update
    required: false
    default: "chore: update merged contributors"

runs:
  using: composite
  steps:
    - uses: actions/setup-python@v5
      with:
        python-version: "3.12"
    - uses: astral-sh/setup-uv@v4
    - name: Install dependencies
      run: uv sync --frozen --project ${{ github.action_path }}
      shell: bash
    - name: Run allcontributors-merge
      run: uv run --project ${{ github.action_path }} python -m allcontributors_merge
      shell: bash
      env:
        INPUT_ORG: ${{ inputs.org }}
        INPUT_OUTPUT_PATH: ${{ inputs.output_path }}
        INPUT_COMMIT_MESSAGE: ${{ inputs.commit_message }}
        GITHUB_TOKEN: ${{ github.token }}
```

- [ ] **Step 2: Create `.github/workflows/ci.yml`**

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - uses: astral-sh/setup-uv@v4
      - run: uv sync
      - run: uv run pytest -v
```

- [ ] **Step 3: Run full test suite one final time**

Run: `uv run pytest -v`

Expected: All tests PASS. Good time to commit.
