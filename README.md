# .github

Organization-wide GitHub files for getmetal: the public profile (`profile/`) and workflow templates (`workflow-templates/`).

## New repository

Every getmetal repository with pull request CI must pass one check, `CI passed`, before a pull request merges. The check is the `ci-passed` job of `workflow-templates/ci-passed.yml`; its `name` sets the check name. The org ruleset `Required CI` requires it on the default branch of each repository whose `required-ci` property is `yes`. One ruleset covers every repository, so a new repository needs no ruleset of its own.

The check runs from the pull request's own workflow file, so a pull request can change what it tests. The org ruleset `Default branch review` requires an approval after the last push, so the reviewer must check every change under `.github/workflows/`.

In the first pull request of a new repository:

1. Add a workflow from the template: Actions → New workflow → **CI passed gate**.
2. Replace the placeholder `test` job with the repository's checks.
3. Keep the `ci-passed` job, and list every other job of the workflow in its `needs`. The job fails when a job is missing from `needs`, or when a job in `needs` fails or is cancelled. A job that its own `if` skips counts as passed.
4. Do not add `paths` or `paths-ignore` filters to the `pull_request` trigger, and keep the default branch in any `branches` filter. Do not skip CI with `[skip ci]` in a commit message. A pull request whose workflow does not run never reports `CI passed`, so it cannot merge.

A repository with no code to test: ask an org owner to set its `required-ci` property to `no`.

When `required-ci` is `yes` and the default branch has no gate job, each pull request shows `CI passed` as "Expected — Waiting for status to be reported" and cannot merge. A pull request that adds the workflow reports `CI passed` itself.
