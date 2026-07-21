# Render CLI Command Patterns

Load this reference for task-specific Render commands after the main workflow identifies the workspace and target resource.

## Output and Confirmation

Use JSON for agent parsing:

```bash
render services --output json
render deploys list <serviceID> --output json
```

Use `--confirm` only for explicitly approved mutating commands that support it:

```bash
render pg create --name <name> --environment <environmentID> --confirm --output json
```

## Services

List services and datastores:

```bash
render services --output json
```

Filter by environment:

```bash
render services --environment-ids <environmentID> --output json
```

Create a service only when the user provides the repo, type, runtime, commands, and intended workspace:

```bash
render services create --name <name> --type <type> --repo <repoURL> --runtime <runtime> --build-command "<command>" --start-command "<command>" --output json
```

Update service settings only after approval:

```bash
render services update <serviceID> --branch <branch> --build-command "<command>" --start-command "<command>" --output json
```

Delete only after explicit user approval:

```bash
render services delete <serviceID> --confirm --output json
```

## Deploys

List deploys:

```bash
render deploys list <serviceID> --output json
```

Trigger a deploy:

```bash
render deploys create <serviceID> --output json
```

Deploy a specific Docker image for image-backed services:

```bash
render deploys create <serviceID> --image <imageURL> --output json
```

## Logs

Tail service logs:

```bash
render logs --resources <serviceID> --tail
```

Query a time range:

```bash
render logs --resources <serviceID> --start 2026-03-01T00:00:00Z --end 2026-03-01T01:00:00Z --output json
```

Use the user's exact absolute dates when filtering logs. Avoid vague relative windows when debugging an incident.

## Datastores

Open an interactive Postgres session only when the user approves:

```bash
render psql <databaseID>
```

Run a supplied query non-interactively:

```bash
render psql <databaseID> --command "<sql>" --output json
```

Do not display credentials or full connection strings. Redact secret fields before summarizing output.

## Jobs, SSH, and Workflows

Create one-off jobs only after approval:

```bash
render jobs create <serviceID> --start-command "<command>" --output json
```

Use SSH only when the user asks for an interactive shell or direct instance investigation:

```bash
render ssh <serviceID>
render ssh <serviceID> --ephemeral
```

Release workflow versions:

```bash
render workflows versions release <workflowID> --output json
render workflows versions release <workflowID> --commit <commitSHA> --wait --output json
```

## Agent Skills

Render CLI can manage Render-provided agent skills:

```bash
render skills list
render skills install --dry-run
render skills install --tool codex --scope user
render skills update
render skills remove
```

Use `--dry-run` before installing or removing when the command supports it.
