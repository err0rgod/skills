# Render CLI Operations

Load this reference when Render CLI is missing, authentication is needed, automation is requested, or the local config location matters.

## Install or Upgrade

First check whether `render` is already available:

```bash
render --version
```

If it is missing, use the official install method for the user's OS from:

```text
https://render.com/docs/cli
```

Ask for authorization before downloading or executing installers. After installation, open a new terminal if PATH changed and verify with `render --version`.

## Local Login

Use browser-based login:

```bash
render login
```

The browser opens a Render Dashboard authorization page. The user must authorize the CLI themselves. Do not ask the user to paste the resulting token or browser code.

After login, list workspaces:

```bash
render workspaces --output json
```

Set the active workspace when necessary:

```bash
render workspace set
```

## Automation

For CI or scripted use, require `RENDER_API_KEY` to be provided by the environment. Do not write it to files.

```bash
RENDER_API_KEY=<provided-by-ci> render services --output json
```

In PowerShell:

```powershell
$env:RENDER_API_KEY = '<provided-by-ci>'
render services --output json
Remove-Item Env:\RENDER_API_KEY
```

Do not echo API keys. Prefer CI secret stores.

## Config

The default local config path documented by Render is:

```text
$HOME/.render/cli.yaml
```

Override only for a task-scoped reason:

```bash
RENDER_CLI_CONFIG_PATH=<path> render services --output json
```

Never commit `.render/`, `cli.yaml`, or files containing Render credentials.

## Troubleshooting

Use command-specific help before guessing flags:

```bash
render help <command>
```

If commands are unexpectedly interactive in automation, add:

```bash
--output json --confirm
```

Use `--confirm` only for an action the user already approved.
