# GitHub CLI Operations

Load this reference when `gh` is missing, authentication is needed, token environment variables matter, or GitHub Enterprise is involved.

## Install or Upgrade

Check first:

```bash
gh --version
```

If missing, use the official install instructions for the user's OS:

```text
https://github.com/cli/cli#installation
https://cli.github.com/
```

Ask for authorization before downloading or executing installers. Verify with `gh --version` after installation.

## Authentication

Check status:

```bash
gh auth status
```

Local browser login:

```bash
gh auth login
```

For GitHub Enterprise:

```bash
gh auth login --hostname <hostname>
```

Do not ask for tokens or browser codes. Let the user complete interactive authentication.

## Token Environment Variables

For `github.com` or `ghe.com` subdomains, GitHub CLI checks these in order:

```text
GH_TOKEN
GITHUB_TOKEN
```

For GitHub Enterprise Server:

```text
GH_ENTERPRISE_TOKEN
GITHUB_ENTERPRISE_TOKEN
```

Use these only when already available or explicitly configured by the user/CI. Do not echo values.

## Repository Selection

Use current git context when it is clearly the intended repository:

```bash
gh repo view --json nameWithOwner,url,defaultBranchRef
```

For ambiguity, pass:

```bash
-R OWNER/REPO
```

For commands outside a repository, set `GH_REPO` for the current process only:

```bash
GH_REPO=OWNER/REPO gh issue list --json number,title,url
```

In PowerShell:

```powershell
$env:GH_REPO = 'OWNER/REPO'
gh issue list --json number,title,url
Remove-Item Env:\GH_REPO
```

## Non-Interactive Formatting

Many commands support:

```bash
--json <fields>
--jq <expression>
--template <template>
```

Find available JSON fields by running the command with `--json` and no fields.

## Debugging

Use:

```bash
gh help <command>
gh help formatting
gh help environment
```

Use `GH_DEBUG=api` only for troubleshooting and redact headers, tokens, cookies, and private payloads from summaries.
