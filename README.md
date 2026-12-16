# gha-workflow-superdataset
Reference workflow

`update.yml` is the workflow that every template repository (`templateflow/tpl-<Name>`) runs
as `.github/workflows/update-superdataset.yml`. It calls
[templateflow/actions-template](https://github.com/templateflow/actions-template), which syncs
the template to GIN, exports it to the `templateflow` S3 bucket, and points the superdataset
(`templateflow/templateflow`) at the pushed commit. The intake
([templateflow/actions-intake](https://github.com/templateflow/actions-intake)) adds it to each
new template, whose first run creates the S3 remote; copies in older templates are updated by
hand.

- It runs on pushes to `master` or `main`, and on demand (`workflow_dispatch`).
- A push that changes only files under `.github/` (such as a new copy of this workflow) does
  not run it: there is nothing to sync.
- It runs only in repositories of the `templateflow` organization, which hold the secrets: a
  fork or a copy elsewhere skips the job instead of failing.
- It runs on `ubuntu-26.04`, pinned rather than `ubuntu-latest`.
- Secrets: `TEMPLATEFLOW_SSH_KEY` (GitHub and GIN), `AWS_ACCESS_KEY_ID` and
  `AWS_SECRET_ACCESS_KEY` (the bucket), all organization secrets.
