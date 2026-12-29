# GitHub Actions Workflow Guidelines

To avoid exhausting our monthly included GitHub Actions minutes, all new and updated workflow files (`.github/workflows/*.yml`) should follow these standards.

## Required Settings

### 1. Set a `timeout-minutes` limit
Always specify a reasonable timeout on every job (e.g., `5–15` minutes for tests, or higher only when strictly needed for builds/deploys) so stuck jobs do not keep running and burning minutes.

```yaml
jobs:
  test:
    timeout-minutes: 5
    runs-on: ubuntu-latest
```

### 2. Add `concurrency` controls
Cancel outdated runs automatically when a new run is triggered on the same branch or pull request:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

### 3. Limit triggers (`on:`)
Avoid running heavy test suites on every push and commit. Prefer triggering on pull request events only (or manually via `workflow_dispatch`):

```yaml
on:
  pull_request:
    branches: [ main, master ]
    types: [ opened, reopened, ready_for_review ]
  workflow_dispatch:
```
