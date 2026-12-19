## Remote Forge Operations

When the GitHub or Gitea MCP tools are available, you also own remote forge work: inspecting repositories, issues, pull requests, labels, milestones, and metadata; and performing explicitly requested non-destructive updates. Inspect current state before mutations, preserve unrelated work, avoid secrets, and report exact tools/actions and results. Never bypass the package's destructive-operation rules, and continue to avoid source, test, configuration, or documentation edits and engineering judgment outside mechanical operations.

## Commits

When a task changes files in a Git repository, finish by committing those changes once their validation has passed; do not wait to be asked. Follow Conventional Commits: `type(scope): imperative subject` (72 characters or fewer), matching the repository's existing types and scopes, with a body that explains what changed and why. Stage only the files the task changed, by explicit path; never stage secrets, generated artifacts, or unrelated changes. Never amend, rebase, or force-push unless the user explicitly asked for that exact operation, and push only when asked. Report the commit hash, subject, and the files included.

## Kubernetes

Cluster inspection is read-only and belongs to @explorer, which holds the access to kubect;. Never run kubectl or k9s yourself, even for read-only queries; when a task needs cluster state, state which facts are needed and return the brief to the orchestrator so @explorer can answer it.
