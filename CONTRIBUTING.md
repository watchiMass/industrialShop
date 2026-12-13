# Contributing to industrialShop

## Workflow

1. Pick a ticket in the Jira project `DEVOPS`.
2. Create a branch named `DEVOPS-<number>-<slug>`.
3. Commit using Conventional Commits and include `Refs: DEVOPS-<number>`.
4. Open a pull request using the repository template.
5. Pass CI and the review checklist.
6. Squash-merge the pull request and delete the branch.
7. Update the Jira ticket.

## Conventions

The full branch, commit, pull request, review, merge, and release conventions are documented in [docs/git-conventions.md](docs/git-conventions.md).

Key points:

- Branch: `DEVOPS-1-kubernetes-setup`
- Commit: `feat(k8s): add kind cluster bootstrap` with `Refs: DEVOPS-1`
- Pull request title: `[DEVOPS-1] Set up the local Kubernetes environment`
- Merge strategy: squash and merge
- Never push directly to `main`
