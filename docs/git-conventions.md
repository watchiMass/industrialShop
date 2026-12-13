# Git and Pull Request Conventions — industrialShop

## 1. Source of truth

- **Jira project `DEVOPS`** is the source of truth for work items.
- **GitHub** is the source of truth for code, Helm charts, environment configuration, GitOps definitions, and documentation.
- Every change starts from a Jira ticket and ends with a merged pull request.

## 2. Branch naming

Format:

```text
DEVOPS-<issue-number>-<short-slug>
```

Rules:

- Use the exact Jira key, for example `DEVOPS-1`.
- Do **not** zero-pad the issue number. `DEVOPS-001` is not a Jira key and will not link to `DEVOPS-1`.
- Use lowercase words separated by hyphens.
- Keep the branch name under 60 characters.
- One branch per Jira ticket. Do not mix unrelated tickets.
- Branch from `main` and keep the branch up to date.

Examples:

```text
DEVOPS-1-kubernetes-setup
DEVOPS-4-frontend-helm-chart
DEVOPS-10-cicd-pipeline
```

## 3. Commit messages

Follow Conventional Commits:

```text
<type>(<scope>): <subject>

<body>

Refs: DEVOPS-<number>
```

Allowed types:

- `feat` — new capability
- `fix` — bug fix
- `docs` — documentation
- `test` — tests
- `ci` — CI/CD configuration
- `build` — build or packaging
- `chore` — maintenance
- `refactor` — restructuring without behavior change
- `perf` — performance improvement
- `security` — security hardening

Suggested scopes:

- `k8s`, `helm`, `env`, `ci`, `gitops`, `security`, `observability`, `docs`, `repo`

Rules:

- Subject: imperative, lowercase, no trailing period, maximum 72 characters.
- Body: explain **why**, not only what. Wrap at 72 characters.
- Footer: include `Refs: DEVOPS-<number>`; add `BREAKING CHANGE:` when applicable.
- Keep one logical change per commit.
- Do not commit secrets, credentials, generated artifacts, or local environment files.

Examples:

```text
feat(k8s): add kind cluster bootstrap

Document the local cluster lifecycle and the required tool versions.

Refs: DEVOPS-1
```

```text
docs(repo): document git and pull request conventions

Refs: DEVOPS-1
```

## 4. Pull requests

- Title format: `[DEVOPS-<number>] <ticket title>`.
- Use the pull request template in `.github/pull_request_template.md`.
- Keep pull requests small and focused. Split a change larger than roughly 400 changed lines.
- Open a draft pull request for early feedback when the work is still in progress.
- Link the Jira ticket in the title and description.
- Include test evidence, risks, and rollback notes.
- Resolve all review conversations before merging.

Examples:

```text
[DEVOPS-1] Set up the local Kubernetes environment
[DEVOPS-4] Create the first frontend Helm chart
```

## 5. Review and merge

- At least one review before merge when a reviewer is available.
- During the solo phase: use the self-review checklist and CI as the gate; enable required approvals when a second contributor joins.
- Use **squash and merge**.
- Delete the branch after merge.
- Do not push directly to `main`.
- Keep `main` linear; do not create merge commits.
- Update the branch before merging.

## 6. Releases

- Use Semantic Versioning tags: `vMAJOR.MINOR.PATCH`.
- Tag from `main` after the pull request is merged.
- Release notes summarize the included Jira tickets.
- Never rewrite or reuse a published tag.

## 7. Branch protection checklist

Configure these rules on `main` in GitHub:

- Require a pull request before merging.
- Require status checks to pass.
- Require branches to be up to date before merging.
- Require conversation resolution.
- Disallow force pushes.
- Disallow branch deletion.
- Require linear history.
- Required approvals: `0` during the solo phase, `1` when a reviewer exists.

## 8. Jira and GitHub integration

- GitHub for Jira links branches, commits, and pull requests when they contain the exact Jira key.
- Use `DEVOPS-1`, not `DEVOPS-001`.
- The **Development** panel on the Jira ticket is the reference for linked activity.
- Put the key in both the branch name and the pull request title for reliable linking.

## 9. Definition of Done

A change is done when:

- The implementation, configuration, or documentation is complete.
- Tests pass locally and in CI.
- The pull request is reviewed.
- The Jira ticket is updated.
- Documentation is updated.
- No secret material is committed.
