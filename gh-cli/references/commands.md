# GitHub CLI Command Patterns

Load this reference for task-specific `gh` commands after resolving the target repository.

## Repository Context

Use `-R OWNER/REPO` when the current directory is not the target repository:

```bash
gh repo view OWNER/REPO --json nameWithOwner,url,defaultBranchRef,visibility
gh issue list -R OWNER/REPO --json number,title,state,url
```

Set `GH_REPO=OWNER/REPO` only for the current process when many commands target the same repo.

## Issues

List and view:

```bash
gh issue list --state open --json number,title,author,labels,assignees,updatedAt,url
gh issue view <number> --json number,title,body,state,author,labels,comments,url
```

Create or edit only after approval:

```bash
gh issue create --title "<title>" --body "<body>" --label "<label>"
gh issue edit <number> --add-label "<label>" --add-assignee "<login>"
gh issue close <number> --comment "<reason>"
```

## Pull Requests

Inspect:

```bash
gh pr list --state open --json number,title,author,headRefName,baseRefName,updatedAt,url
gh pr view <number> --json number,title,body,state,author,headRefName,baseRefName,files,commits,reviews,comments,statusCheckRollup,url
gh pr diff <number>
gh pr checks <number>
```

Create, review, or merge only after approval:

```bash
gh pr create --base <base> --head <branch> --title "<title>" --body "<body>"
gh pr review <number> --comment --body "<review>"
gh pr review <number> --approve --body "<reason>"
gh pr merge <number> --squash --delete-branch
```

Before merge, inspect checks and review state. Do not merge when checks are failing unless the user explicitly accepts that risk.

## Actions and Workflows

List runs:

```bash
gh run list --json databaseId,workflowName,displayTitle,status,conclusion,createdAt,updatedAt,url
gh run view <runID> --json databaseId,status,conclusion,jobs,url
gh run view <runID> --log
```

Rerun, cancel, or dispatch only after approval:

```bash
gh run rerun <runID>
gh run cancel <runID>
gh workflow run <workflow> --ref <branch>
```

## Releases

Inspect releases:

```bash
gh release list
gh release view <tag> --json tagName,name,isDraft,isPrerelease,publishedAt,assets,url
```

Create or edit releases only after approval:

```bash
gh release create <tag> --title "<title>" --notes "<notes>"
gh release upload <tag> <files>
gh release edit <tag> --draft=false
```

## Secrets and Variables

List names only:

```bash
gh secret list
gh variable list
```

Set or delete only after approval. Never print the secret value:

```bash
gh secret set <name>
gh variable set <name> --body "<value>"
gh secret delete <name>
gh variable delete <name>
```

Prefer reading secret values from a secure prompt, file descriptor, or CI secret store rather than command history.

## GitHub API

Use `gh api` for endpoints not covered by high-level commands:

```bash
gh api repos/{owner}/{repo}/issues --paginate --jq 'map({number,title,state,html_url})'
gh api graphql -f query='<graphql-query>'
```

Use `--method`, `--field`, and `--input` instead of hand-built JSON in shell strings when possible:

```bash
gh api repos/{owner}/{repo}/dispatches --method POST --field event_type=<event>
```

Mutating API calls require explicit user approval.

## Agent Skills

GitHub CLI can manage agent skills:

```bash
gh skill search <query>
gh skill preview <owner>/<repo> <skill>
gh skill install <owner>/<repo> <skill> --scope user
gh skill update <skill>
gh skill publish --dry-run
```

Use `preview` or `--dry-run` before installing or publishing when available.
