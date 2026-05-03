# Release System Guide

How OpenZIM MCP gets versioned, released, published to PyPI, and pushed to GHCR.

## Overview

Releases are driven by [release-please](https://github.com/googleapis/release-please) reading conventional commits on `main`. When a release PR is merged, GitHub Actions builds and publishes the wheel to PyPI (via Trusted Publishing), creates the GitHub Release, and pushes a multi-arch Docker image to `ghcr.io/cameronrye/openzim-mcp`.

## Release System Architecture

### Components

```
┌──────────────────────────────────────────────────────────────────┐
│                    Release System Architecture                   │
│                                                                  │
│  ┌────────────┐  ┌────────────┐  ┌──────────────────────────┐    │
│  │Conventional│  │  Release   │  │    GitHub Actions        │    │
│  │  Commits   │  │   Please   │  │       Workflows          │    │
│  │            │  │            │  │                          │    │
│  │ feat: ...  │  │ • Version  │  │ • test.yml (CI)          │    │
│  │ fix:  ...  │  │ • Changelog│  │ • release-please.yml     │    │
│  │ perf: ...  │  │ • Tag      │  │ • release.yml (PyPI)     │    │
│  │ docs: ...  │  │ • llm.txt  │  │ • docker-publish.yml     │    │
│  │            │  │   bump     │  │ • tag-release.yml        │    │
│  └────────────┘  └────────────┘  └──────────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
```

### Release Flow

```
1. Developer commits (conventional format)
   ↓
2. release-please.yml analyses commit history on push to main
   ↓
3. Version calculated (SemVer)
   ↓
4. Release PR created (updates CHANGELOG.md, pyproject.toml,
   __init__.py, .release-please-manifest.json, website/llm.txt)
   ↓
5. Review & merge release PR
   ↓
6. release-please pushes the v<X.Y.Z> tag
   ↓
7. release.yml triggers on the tag:
   ↓     - validate-and-prepare (version sync check)
   ↓     - download ZIM test data + run integration tests
   ↓     - build wheel + sdist
   ↓     - publish to PyPI via Trusted Publishing (OIDC, no token)
   ↓     - create GitHub Release with notes extracted from CHANGELOG
   ↓
8. docker-publish.yml triggers on the tag:
        - build multi-arch image (linux/amd64 + linux/arm64)
        - push to ghcr.io/cameronrye/openzim-mcp:<X.Y.Z> and :latest
```

Note: release-please is configured with `skip-github-release: true` — the GitHub Release is created by `release.yml` *after* PyPI upload succeeds (so PyPI failure doesn't leave an orphan release).

## Conventional Commits

### Commit Format

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Commit Types

| Type | Description | Version Impact | Example |
|------|-------------|----------------|---------|
| `feat` | New feature | Minor (0.x.0) | `feat: add search suggestions endpoint` |
| `fix` | Bug fix | Patch (0.0.x) | `fix: resolve path traversal vulnerability` |
| `feat!` | Breaking change | Major (x.0.0) | `feat!: change API response format` |
| `docs` | Documentation | None | `docs: update installation instructions` |
| `style` | Code style | None | `style: format code with black` |
| `refactor` | Code refactoring | None | `refactor: improve cache implementation` |
| `test` | Add/update tests | None | `test: add integration tests` |
| `chore` | Maintenance | None | `chore: update dependencies` |
| `perf` | Performance | Patch (0.0.x) | `perf: optimize search algorithm` |

### Breaking Changes

Indicate breaking changes with `!` or `BREAKING CHANGE:` footer:

```bash
# Method 1: Exclamation mark
feat!: change search API response format

# Method 2: Footer
feat: update search functionality

BREAKING CHANGE: Search results now return different JSON structure
```

### Examples

**Feature Addition**:

```bash
feat: add streamable HTTP transport with bearer-token auth

Adds --transport http with safe-default startup check, CORS
allow-list, and /healthz/readyz endpoints.

Closes #123
```

**Bug Fix**:

```bash
fix: resolve cache invalidation issue

Cache entries were not being properly invalidated when TTL expired,
causing stale data to be returned. This fix ensures proper cleanup.

Fixes #456
```

**Documentation Update**:

```bash
docs: add smart retrieval system guide

Comprehensive documentation for the intelligent entry retrieval
system including configuration options and troubleshooting.
```

## Release Process

### Automatic Releases (Recommended)

1. **Write Conventional Commits**:

   ```bash
   git commit -m "feat: add new search feature"
   git push origin main
   ```

2. **Release Please Creates PR**:
   - Analyzes commit history
   - Calculates next version
   - Updates CHANGELOG.md
   - Creates release PR

3. **Review and Merge**:
   - Review the release PR
   - Approve and merge
   - Automatic release triggered

4. **Automated Deployment**:
   - Tests run automatically
   - Package built and uploaded to PyPI
   - GitHub release created

### Manual Releases

For emergency releases or special cases:

1. **Trigger Manual Release**:
   - Go to GitHub Actions
   - Select "Release" workflow
   - Click "Run workflow"
   - Specify tag (optional)

2. **Direct Tag Creation**:

   ```bash
   git tag v0.5.0
   git push origin v0.5.0
   ```

### Release Validation

The system includes comprehensive validation:

#### Version Synchronization

- Validates `pyproject.toml` version
- Validates `__init__.py` version
- Ensures consistency across files

#### Testing Requirements

- All tests must pass
- Code coverage requirements met
- Security scans completed

#### Build Validation

- Package builds successfully
- Dependencies resolved correctly
- Distribution files created

## Configuration

### Release Please Configuration

**`.release-please-config.json`** (real config — verify against [the file in main](https://github.com/cameronrye/openzim-mcp/blob/main/release-please-config.json)):

```json
{
  "packages": {
    ".": {
      "release-type": "python",
      "package-name": "openzim-mcp",
      "changelog-sections": [
        {"type": "feat",     "section": "### Added",         "hidden": false},
        {"type": "fix",      "section": "### Fixed",         "hidden": false},
        {"type": "perf",     "section": "### Performance",   "hidden": false},
        {"type": "deps",     "section": "### Dependencies",  "hidden": false},
        {"type": "revert",   "section": "### Reverted",      "hidden": false},
        {"type": "docs",     "section": "### Documentation", "hidden": false},
        {"type": "refactor", "section": "### Refactored",    "hidden": false},
        {"type": "style",    "section": "### Style",         "hidden": true},
        {"type": "test",     "section": "### Tests",         "hidden": true},
        {"type": "build",    "section": "### Build System",  "hidden": true},
        {"type": "ci",       "section": "### CI/CD",         "hidden": true},
        {"type": "chore",    "section": "### Maintenance",   "hidden": true}
      ],
      "extra-files": [
        {"type": "generic", "path": "website/llm.txt", "glob": false}
      ],
      "bump-minor-pre-major": true,
      "bump-patch-for-minor-pre-major": false,
      "draft": false,
      "prerelease": false,
      "draft-pull-request": false,
      "include-component-in-tag": false,
      "include-v-in-tag": true,
      "pull-request-title-pattern": "chore: release ${version}",
      "tag-separator": "-",
      "skip-github-release": true,
      "release-search-depth": 400,
      "commit-search-depth": 500
    }
  }
}
```

Things worth calling out:

- **`extra-files` bumps `website/llm.txt`** on every release so the site's LLM-facing version line stays in sync.
- **`skip-github-release: true`** — release-please does NOT create the GitHub Release. `release.yml` does, after PyPI upload succeeds.
- **`bump-patch-for-minor-pre-major: false`** — pre-1.0, `feat:` commits bumped the minor; `fix:` did not auto-bump the patch on a pre-major.
- Section names use markdown heading prefixes (`### Added`, `### Fixed`, ...), not the bare `Features` / `Bug Fixes` style.

### GitHub Actions Workflows

The actual workflow files (in `.github/workflows/`) are richer than the schematics below — these are summaries; see the files for full step lists.

#### `release-please.yml`

Triggered on push to `main` and `workflow_dispatch`. Permissions: `contents/pull-requests/actions: write`. Steps:

1. Run `googleapis/release-please-action` against `release-please-config.json` + `.release-please-manifest.json`.
2. `notify-release-pr` job posts a comment with the PR diff summary.
3. `validate-release` job (post-merge): compares the tag, `pyproject.toml`, `__init__.py`, and `.release-please-manifest.json` to ensure they all agree.
4. `trigger-release` job: pushes the version tag (which triggers `release.yml`).

#### `release.yml`

Triggered on tag push (`v*`) and `workflow_dispatch` with optional `create_tag` / `release_type` inputs.

1. **`validate-and-prepare`** — checkout, version sync check, optional tag creation.
2. **Test** — install deps, download ZIM test data (`make download-test-data`), run unit + integration tests.
3. **Build** — `python -m build` → wheel + sdist.
4. **Publish to PyPI** — uses **PyPI Trusted Publishing** (`id-token: write`, environment `pypi`); no API token is stored in the repo. `skip-existing: true` so re-runs against an already-published version don't fail.
5. **Create GitHub Release** — extracts notes from `CHANGELOG.md` for the released version via regex, attaches the built wheel + sdist.

#### `docker-publish.yml`

Triggered on tag push (`v*`).

1. Set up QEMU + buildx for cross-arch builds.
2. Log in to `ghcr.io`.
3. `docker buildx build --platform linux/amd64,linux/arm64 --push -t ghcr.io/cameronrye/openzim-mcp:<version> -t ghcr.io/cameronrye/openzim-mcp:latest`.

#### `tag-release.yml`

Fallback workflow for emergency tag-only releases when release-please isn't appropriate (e.g. you've already created the tag manually). Same pipeline as `release.yml` triggered explicitly.

## Release history

For the full version history and what shipped in each release, see the [CHANGELOG](https://github.com/cameronrye/openzim-mcp/blob/main/CHANGELOG.md). Release tags are at [github.com/cameronrye/openzim-mcp/releases](https://github.com/cameronrye/openzim-mcp/releases).

## Troubleshooting

### Common Issues

#### Issue: Release Please Not Creating PR

**Symptoms**: No release PR after conventional commits
**Causes**:

- Non-conventional commit messages
- No releasable changes
- Workflow permissions

**Solutions**:

1. Check commit message format
2. Verify workflow permissions
3. Manually trigger workflow

#### Issue: Version Synchronization Failure

**Symptoms**: Release workflow fails with version mismatch
**Causes**:

- Manual version edits
- Merge conflicts
- Incomplete updates

**Solutions**:

1. Check `pyproject.toml` and `__init__.py`
2. Ensure versions match
3. Re-run release process

#### Issue: PyPI Deployment Failure

**Symptoms**: Package build succeeds but PyPI upload fails
**Causes**:

- PyPI Trusted Publishing OIDC misconfiguration (project name / environment mismatch)
- Version already exists on PyPI (re-run case)
- Package validation errors

**Solutions**:

1. Verify the `pypi` environment is configured in repo Settings → Environments and the OIDC publisher is registered on PyPI for this repo+workflow+environment combination.
2. The workflow uses `skip-existing: true`, so re-runs against an already-published version are non-fatal — but a true conflict (same version, different artifact) requires bumping the version.
3. Run `twine check dist/*` locally to validate package structure.

There are no PyPI API tokens stored in the repo to rotate — Trusted Publishing uses short-lived OIDC tokens.

### Diagnostic Commands

#### Check Release Status

```bash
# View recent releases
gh release list

# Check workflow status
gh run list --workflow=release.yml
```

#### Validate Version Sync

```bash
# Check pyproject.toml version
grep version pyproject.toml

# Check __init__.py version
grep __version__ openzim_mcp/__init__.py
```

#### Test Release Process

```bash
# Dry run release
python -m build
twine check dist/*
```

---

**Source files:** [release-please-config.json](https://github.com/cameronrye/openzim-mcp/blob/main/release-please-config.json), [.github/workflows/release-please.yml](https://github.com/cameronrye/openzim-mcp/blob/main/.github/workflows/release-please.yml), [.github/workflows/release.yml](https://github.com/cameronrye/openzim-mcp/blob/main/.github/workflows/release.yml), [.github/workflows/docker-publish.yml](https://github.com/cameronrye/openzim-mcp/blob/main/.github/workflows/docker-publish.yml).