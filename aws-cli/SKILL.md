---
name: aws-cli
description: Set up, authenticate, verify, or repair AWS CLI v2 and the AWS Agent Toolkit for an AI coding agent. Use when asked to install or update AWS CLI, sign in with `aws login`, configure a default AWS Region, verify the active AWS identity, configure or diagnose `aws configure agent-toolkit`, list Agent Toolkit skills, or add AWS experience rules to Claude Code, Codex, Cursor, or Kiro. Do not use for unrelated AWS resource provisioning or application deployment.
---

# Set Up AWS CLI and Agent Toolkit

Follow this workflow in order. Explain each step, why it is needed, and the command before running it.

## Guardrails

- Detect the operating system before asking the user for information.
- Require a default AWS Region. Use a Region already supplied by the user; otherwise ask for it after detecting the operating system.
- Never ask for, accept, print, or store an AWS access key, secret key, session token, password, or browser authentication code.
- Authenticate only through the browser-based `aws login` flow. Let the user complete authentication themselves.
- Tell the user that login credentials are valid for 12 hours and can be renewed for up to 90 days without browser reauthentication.
- Distinguish the user's default Region from the Agent Toolkit service Region. Always use `us-east-1` for Agent Toolkit commands.
- Ask for authorization before downloading and executing an installer when the active harness requires approval.
- Stop after any unexpected failure. Report the complete command error, do not run the next step, and let the user abort at any time.
- Do not require Node.js, Python, or another runtime. Use only the platform shell and the official installer.
- Preserve existing agent instruction files. Never overwrite unrelated content when adding AWS rules.

## 1. Detect the platform and prerequisites

Use session context first. If the operating system is not known, run:

- macOS or Linux: `uname -s`
- PowerShell on Windows: `$env:OS`

If detection fails, ask which operating system the user is using.

Verify `curl` on macOS/Linux or PowerShell on Windows. Verify connectivity to `https://awscli.amazonaws.com`. If a prerequisite is missing, explain it clearly and ask whether the user wants to install or resolve it before continuing.

## 2. Install or update AWS CLI v2

Read and follow exactly one platform guide:

- macOS or Linux: [references/macos-linux.md](references/macos-linux.md)
- Windows: [references/windows.md](references/windows.md)

Confirm success with `aws --version`. Do not continue until `aws` is available in the current shell.

## 3. Configure the default Region and sign in

Replace `<REGION>` with the user's Region:

```bash
aws configure set region <REGION>
aws login --region <REGION>
```

Wait for `aws login` to exit. If no browser opens, give the user the URL printed by the command and ask them to open it manually. Do not continue until login succeeds.

## 4. Verify the active identity

Run:

```bash
aws sts get-caller-identity
```

Confirm that it returns an account ID, ARN, and user ID. Do not copy identity output into persistent files or public logs.

## 5. Configure Agent Toolkit

Use the fixed service Region, regardless of the user's default Region:

```bash
aws configure agent-toolkit --yes --region us-east-1
```

If `--yes` is unsupported, retry without it:

```bash
aws configure agent-toolkit --region us-east-1
```

If the wizard requires an interactive terminal, ask the user to run the second command in their terminal. Wait for their confirmation before continuing.

## 6. Verify Agent Toolkit

Run:

```bash
aws agent-toolkit list-available-skills --region us-east-1
```

Confirm that the output contains available skills with names, descriptions, versions, and categories.

## 7. Install AWS experience rules

Read [references/harness-rules.md](references/harness-rules.md). Detect the active AI coding harness, retrieve the full official AWS rules file, and integrate it into the correct project instruction location without discarding existing instructions.

## 8. Finish

Only after every requested step succeeds, tell the user:

> The AWS CLI and Agent Toolkit setup is complete. Start a new agent session before creating AWS resources.

For a recognized error at any stage, read [references/troubleshooting.md](references/troubleshooting.md), apply only the matching recovery, and retry the failed step before proceeding.
