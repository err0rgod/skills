---
name: gh-cli
description: Use GitHub CLI `gh` for GitHub work from an AI coding agent. Use when asked to authenticate or verify GitHub CLI, inspect repositories, issues, pull requests, checks, workflow runs, releases, gists, discussions, projects, secrets, variables, labels, search results, GitHub API data, GitHub Enterprise hosts, or GitHub agent skills. Also use for creating comments, issues, pull requests, reviews, releases, workflow dispatches, repository settings changes, and other GitHub operations through `gh`. Do not use for non-GitHub hosting providers.
---

# GitHub CLI

Use `gh` to operate GitHub from the terminal. Prefer read-only commands first, make the target repository explicit, and require clear user intent before mutating GitHub state.

## Guardrails

- Never ask the user to paste a GitHub token, password, 2FA code, SSH private key, or one-time browser code.
- Prefer browser-based `gh auth login` for local authentication. Use `GH_TOKEN`, `GITHUB_TOKEN`, `GH_ENTERPRISE_TOKEN`, or `GITHUB_ENTERPRISE_TOKEN` only when already present or explicitly provided through a secure environment.
- Do not print tokens, secret values, private key material, webhook secrets, Actions secrets, or full credential-bearing URLs.
- Run `gh auth status` before assuming authentication.
- Determine the target repository from the local git remote, `GH_REPO`, or the user's explicit `OWNER/REPO`. Use `-R OWNER/REPO` when there is any ambiguity.
- Prefer `--json` with explicit fields and `--jq` for parseable output.
- Use `gh help <command>` or the online manual for exact command flags before unfamiliar operations.
- Treat create, edit, close, reopen, merge, delete, release, workflow dispatch, secret/variable changes, repository visibility changes, and permission changes as important actions requiring explicit user approval.
- Do not merge pull requests, delete resources, publish releases, rotate secrets, or change repository settings unless the user explicitly asks for that action.
- Preserve user worktree changes. Do not run destructive git commands while using `gh` unless separately requested.

## Workflow

1. Verify `gh`:

```bash
gh --version
gh help
```

2. Check authentication:

```bash
gh auth status
```

If authentication is missing for local use, run:

```bash
gh auth login
```

Let the user complete the browser flow.

3. Resolve the target repository:

```bash
git remote -v
gh repo view --json nameWithOwner,url,defaultBranchRef
```

When outside a repository or when multiple remotes exist, ask for or use the explicit `OWNER/REPO`.

4. Use read-only inspection before taking action:

```bash
gh pr status
gh issue list --json number,title,state,author,labels,updatedAt
gh run list --json databaseId,displayTitle,status,conclusion,createdAt,headBranch
```

5. Load [references/commands.md](references/commands.md) for task-specific command patterns.

6. Load [references/operations.md](references/operations.md) for installation, environment variables, GitHub Enterprise, or token handling.

## Common Tasks

View a pull request:

```bash
gh pr view <number> --json number,title,state,author,headRefName,baseRefName,mergeable,reviewDecision,statusCheckRollup,url
```

Comment on an issue or pull request after approval:

```bash
gh issue comment <number> --body "<message>"
gh pr comment <number> --body "<message>"
```

Create a pull request:

```bash
gh pr create --base <base> --head <branch> --title "<title>" --body "<body>"
```

Inspect checks:

```bash
gh pr checks <number>
gh run view <runID> --json status,conclusion,jobs,url
```

Call the GitHub API:

```bash
gh api repos/{owner}/{repo}/pulls/<number> --jq '{number,title,state,html_url}'
```

Search:

```bash
gh search issues "<query>" --repo OWNER/REPO --json number,title,state,url
gh search prs "<query>" --repo OWNER/REPO --json number,title,state,url
```

## Output Formatting

Use `--json` only with fields:

```bash
gh pr list --state open --json number,title,author,updatedAt,url
```

Use `--jq` for compact extraction. The `jq` binary does not need to be installed for `gh --jq`:

```bash
gh pr view <number> --json files --jq '.files[].path'
```

## Documentation

Use local help first:

```bash
gh help <command>
```

Official docs:

- `https://cli.github.com/manual/`
- `https://docs.github.com/en/github-cli/github-cli/github-cli-reference`
