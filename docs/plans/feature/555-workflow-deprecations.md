---
title: "Install the updated Triage and credentials workflows"
issue: https://github.com/NobleFactor/devlore.noblefactor.com/issues/555
status: active
created: 2026-12-15
updated: 2026-12-15
documents:
  - kind: Rollout plan
    url: https://github.com/NobleFactor/noblefactor-engprod/blob/develop/docs/plans/feature/688-workflow-deprecations.md#issue-688
    text: "Workflow deprecations across five repositories"
---

# Install the updated Triage and credentials workflows

## Issue 555

- [x] Install the organization Triage workflow, daily credentials check and its script from [the merged engprod templates](https://github.com/NobleFactor/noblefactor-engprod/tree/d055fcf8b3a4002c5647639856ad509a3ae636bb/workflow-templates). Both workflows, the script and its existing configuration match those sources byte for byte. Both workflows parsed, the configuration passed JSON validation, and the script passed Bash syntax, ShellCheck and shfmt checks.
- [ ] Compare both installed workflows, the script and its configuration with the templates published by [the organization rollout](https://github.com/NobleFactor/.github/issues/27) before merging this PR into `develop`.
- [ ] On the default branch, use an ordinary new or transferred issue to verify token creation and Triage placement, and dispatch the credentials workflow to check the repository’s effective `ISSUE_TRACKING_CLIENT_ID`. Record the PR, revision, both run links and attempts on the local issue and [coordinating issue](https://github.com/NobleFactor/noblefactor-engprod/issues/688). Inspect every job’s annotations and full log through cleanup for both deprecation warnings.
