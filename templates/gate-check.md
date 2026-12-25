# The `approved` check

Add as `.github/workflows/gate.yml`, unchanged. `pull_request_target` runs the
base branch's copy, so a pull request cannot rewrite its own check. It checks
out nothing from the pull request; keep it that way.

```yaml
name: gate
on: pull_request_target
permissions: {}
jobs:
  approved:
    runs-on: ubuntu-latest
    steps:
      - env:
          SHA: ${{ github.event.pull_request.head.sha }}
          REPO: ${{ github.event.repository.name }}
        run: |
          git clone --quiet --depth 1 https://github.com/biffjezos/rg
          grep -qxF "$SHA" "rg/approved/$REPO"
```
