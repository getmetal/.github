# .github

Organization-wide GitHub files for getmetal: the public profile (`profile/`) and workflow templates (`workflow-templates/`).

## New repository

Every getmetal repository with pull request CI must pass one check, `CI passed`, before a pull request merges. The check is the `ci-passed` job of `workflow-templates/ci-passed.yml`; the job's `name` sets the check name. The org ruleset `Required CI` requires it on the default branch of each repository whose `required-ci` property is `yes`. One ruleset covers every repository, so a new repository needs no ruleset of its own.

The check runs from the pull request's own workflow file, so a pull request can change what it tests. The org ruleset `Default branch review` requires an approval after the last push, so the reviewer must check every change under `.github/workflows/`.

In the first pull request of a new repository:

1. Add a workflow from the template: Actions → New workflow, then pick the template that `ci-passed.properties.json` names (now **CI passed gate**).
2. Replace the placeholder `test` job with the repository's checks. Put every pull request check in this workflow: the gate does not see jobs in other workflow files.
3. Keep the `ci-passed` job, and set its `needs` as the template's comments say. The job's script decides when it fails.
4. Do not skip a test job with `if` on pull requests: the gate counts a skipped job as passed.
5. Do not add `paths` or `paths-ignore` filters to the `pull_request` trigger, and keep the default branch in any `branches` filter. Do not skip CI with `[skip ci]` in a commit message. A pull request whose workflow does not run never reports `CI passed`, so it cannot merge.

After that pull request merges, ask an org owner to set the repository's `required-ci` property to `yes`. The default is `no`, and the ruleset skips a repository with `no`. A repository with no code to test keeps `no`.

When `required-ci` is `yes`, a pull request whose workflow has no `ci-passed` job shows `CI passed` as "Expected — Waiting for status to be reported" and cannot merge.
