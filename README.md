# Pivulo test backup action

Restore your latest database backup in [Pivulo](https://www.pivulo.dev) from a GitHub workflow. The job fails when the backup does not restore or a check fails, and the job page links to the test report and the signed evidence.

## Usage

1. In Pivulo, open **Settings > API keys** and create a key with **Read and run tests**.
2. In your repository, add it as the secret `PIVULO_API_KEY`.
3. Add a workflow:

```yaml
name: Verify backups restore
on:
  schedule:
    - cron: '0 6 * * *'
  workflow_dispatch:

jobs:
  restore-test:
    runs-on: ubuntu-latest
    steps:
      - uses: pivulo/test-backup-action@v1
        with:
          api-key: ${{ secrets.PIVULO_API_KEY }}
          database: Production Postgres
```

You can also run it right after the job that takes your backup, or before a risky migration.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `api-key` | yes | | API key with "Read and run tests". |
| `database` | yes | | Database name or ID in Pivulo. |
| `timeout` | no | `30m` | Longest wait for the result (`90s`, `30m`, `2h`). |
| `wait` | no | `true` | Set to `false` to start the test without waiting. |
| `cli-version` | no | `1` | Version of the [pivulo CLI](https://www.npmjs.com/package/pivulo). |

## Outputs

| Output | Description |
|---|---|
| `status` | `passed`, `failed`, `error` or `timeout` |
| `run-id` | ID of the restore test |
| `report-url` | Link to the report in Pivulo |
| `verify-url` | Public page that verifies the signed result |

```yaml
      - id: pivulo
        uses: pivulo/test-backup-action@v1
        with:
          api-key: ${{ secrets.PIVULO_API_KEY }}
          database: Production Postgres
      - if: always()
        env:
          STATUS: ${{ steps.pivulo.outputs.status }}
          REPORT: ${{ steps.pivulo.outputs.report-url }}
        run: |
          echo "Restore test $STATUS: $REPORT"
```

## Notes

- Needs Node.js 18 or newer on the runner (GitHub-hosted runners have it).
- Tests started this way count toward your plan's manual tests per 24 hours.
- Logs of public repositories are public. The action prints the database name and test links, never the API key.
- Docs: https://www.pivulo.dev/docs/github-action

## License

MIT
