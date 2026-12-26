# The `ci` check

The default branch's ruleset requires exactly two checks in every repository:
`approved` (templates/gate-check.md) and `ci`. Import templates/ruleset.json,
only into a repository whose `ci` job exists.

`ci` is one job in one workflow, `.github/workflows/ci.yml`. It passes only when
every other pull request job passed. gate.yml stays separate: it is `approved`.

- `ci.yml` runs on every pull request, with no path filter.
- Jobs that live in other workflow files are called from `ci.yml`
  (`uses: ./.github/workflows/x.yml`, which declare `on: workflow_call`).
- `needs` lists every other job of `ci.yml`. A job added later is added there.
- No job runs twice for one pull request.

```yaml
  ci:
    needs: [lint, test]   # every other job
    if: ${{ always() }}   # a skipped required check would count as passed
    runs-on: ubuntu-latest
    steps:
      - env:
          FAILED: ${{ contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled') }}
        run: test "$FAILED" = false
```

A job skipped by its own `if:` does not fail `ci`.
