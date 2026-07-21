---
name: render-cli
description: Manage Render services, datastores, deploys, logs, Blueprints, workspaces, workflows, Postgres access, SSH sessions, and Render agent skills through the official `render` CLI. Use when an AI agent needs to install or verify the Render CLI, authenticate with Render, select a workspace, inspect resources, validate `render.yaml`, trigger or inspect deploys, run one-off jobs, tail service logs, manage service configuration, or automate Render operations in CI. Do not use for unrelated cloud providers.
---

# Render CLI

Use the official `render` CLI to operate Render resources from the terminal. Favor read-only discovery first, make workspace and service identity explicit, and require user confirmation before actions that deploy, restart, mutate, delete, or expose data.

## Guardrails

- Never ask the user to paste a Render API key, CLI token, password, or browser authorization code.
- Prefer browser-based `render login` for local use. Use `RENDER_API_KEY` only when it is already present in the environment or the user explicitly says this is CI/automation.
- Do not print token-bearing environment variables, config files, database URLs, secret values, or full connection strings.
- Run read-only checks before changing resources: `render --version`, `render workspaces --output json`, `render services --output json`, and resource-specific list/view commands.
- Make the active workspace explicit before acting. Use `render workspace set` when needed.
- Prefer resource IDs over names when more than one environment or preview can contain the same name.
- Use `--output json` for agent-readable output when the command supports it.
- Use `--confirm` only when the command supports it and the user has explicitly approved the exact mutating action.
- Treat deploys, restarts, jobs, SSH, database access, service updates, environment changes, and deletes as important actions requiring clear user intent.
- Stop on unexpected errors. Report the command and key error text, then inspect `render help <command>` before retrying with changed flags.

## Workflow

1. Verify the CLI:

```bash
render --version
render help
```

2. Check authentication and workspace context:

```bash
render workspaces --output json
```

If authentication is missing for local use, run:

```bash
render login
```

Let the user complete the browser authorization. Do not ask for the token.

3. Select the intended workspace if it is not already active:

```bash
render workspace set
```

4. Discover resources before acting:

```bash
render services --output json
```

5. Use the task-specific command patterns in [references/commands.md](references/commands.md).

6. For installation, PATH, API key automation, and config location details, read [references/operations.md](references/operations.md).

## Common Tasks

Validate a Blueprint:

```bash
render blueprints validate render.yaml
```

List services and datastores:

```bash
render services --output json
```

Create a deploy after approval:

```bash
render deploys create <serviceID> --output json
```

View logs:

```bash
render logs --resources <serviceID> --tail
```

List deploys:

```bash
render deploys list <serviceID> --output json
```

Open Postgres after approval:

```bash
render psql <databaseID>
```

Use a non-interactive Postgres query only when the query is supplied by the task and does not expose secrets:

```bash
render psql <databaseID> --command "select now();" --output json
```

## CI and Automation

For CI, require an existing `RENDER_API_KEY` environment variable and use explicit non-interactive flags:

```bash
render deploys create <serviceID> --output json
```

Set `RENDER_OUTPUT=json` only for the current command/session when it helps parsing. Do not persist API keys or CLI config into the repository.

## Documentation

Use live help for exact flags:

```bash
render help <command>
```

Official docs:

- `https://render.com/docs/cli`
- `https://render.com/docs/cli-reference`
