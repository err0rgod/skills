# CLI Skills for AI Agents

This repository contains portable Agent Skills that teach AI coding agents how to work with command-line tools through repeatable, safety-conscious workflows.

## Available skills

| Skill | Purpose |
| --- | --- |
| [`aws-cli`](aws-cli/) | Install and authenticate AWS CLI v2, verify identity, configure AWS Agent Toolkit, and install AWS experience rules. |
| [`kimi-webbridge`](kimi-webbridge/) | Control the user's real browser through the local Kimi WebBridge daemon for browsing, search, screenshots, and webpage interaction. |

The AWS workflow is adapted from the official [AWS Agent Toolkit setup instructions](https://github.com/aws/agent-toolkit-for-aws/blob/main/setup-instructions/setup.md).

## Before installing

- Review `SKILL.md` and every bundled reference before giving an agent permission to execute commands.
- Install the whole skill directory, not only `SKILL.md`; some workflows depend on bundled `references/` files.
- Never place AWS access keys, secret keys, session tokens, passwords, or browser codes in this repository or an agent prompt.
- The AWS skill uses browser-based `aws login` and requires shell access, internet access to official AWS endpoints, and permission to execute the AWS installer.

Run the examples below from this repository's root directory.

## Claude Code

Claude Code loads personal skills from `~/.claude/skills/` and project skills from `.claude/skills/`.

Personal installation on macOS or Linux:

```bash
mkdir -p "$HOME/.claude/skills/aws-cli"
cp -R ./aws-cli/. "$HOME/.claude/skills/aws-cli/"
```

Personal installation with PowerShell:

```powershell
$target = Join-Path $HOME '.claude\skills\aws-cli'
New-Item -ItemType Directory -Force $target | Out-Null
Copy-Item -Path '.\aws-cli\*' -Destination $target -Recurse -Force
```

For project-only use, copy the directory to `.claude/skills/aws-cli` in that project. Start Claude Code and invoke `/aws-cli`, or ask Claude to set up AWS CLI and Agent Toolkit. If the top-level skills directory was created during an existing session and is not detected, restart Claude Code.

See the official [Claude Code skills documentation](https://code.claude.com/docs/en/slash-commands).

## Codex

Codex loads user skills from `~/.agents/skills/` and repository skills from `.agents/skills/`.

User installation on macOS or Linux:

```bash
mkdir -p "$HOME/.agents/skills/aws-cli"
cp -R ./aws-cli/. "$HOME/.agents/skills/aws-cli/"
```

User installation with PowerShell:

```powershell
$target = Join-Path $HOME '.agents\skills\aws-cli'
New-Item -ItemType Directory -Force $target | Out-Null
Copy-Item -Path '.\aws-cli\*' -Destination $target -Recurse -Force
```

For repository-only use, copy the directory to `.agents/skills/aws-cli`. In Codex, type `$aws-cli` in the prompt or use `/skills` to select it. Codex normally detects changes automatically; restart it if the skill does not appear.

See the official [Codex skill authoring documentation](https://learn.chatgpt.com/docs/build-skills).

## OpenClaw

Install into the active OpenClaw workspace:

```bash
openclaw skills install ./aws-cli
```

Install into OpenClaw's shared managed skills directory instead:

```bash
openclaw skills install ./aws-cli --global
```

Verify the installation:

```bash
openclaw skills info aws-cli
openclaw skills check
```

Local installs are copied into the target skill directory. Re-run the install command after updating this repository. See the official [OpenClaw skills CLI documentation](https://docs.openclaw.ai/cli/skills).

## NVIDIA NemoClaw

NemoClaw installs a local skill into a running sandbox. Replace `<sandbox-name>` with the registered sandbox name:

```bash
nemoclaw <sandbox-name> skill install ./aws-cli
```

Verify the skill inside an OpenClaw-based sandbox:

```bash
nemoclaw <sandbox-name> exec -- openclaw skills info aws-cli
```

The same install command updates an existing skill in place. Start a new agent session after installation so the sandbox discovers it. To remove it:

```bash
nemoclaw <sandbox-name> skill remove aws-cli
```

See the official [NemoClaw CLI command reference](https://docs.nvidia.com/nemoclaw/latest/user-guide/openclaw/reference/commands).

## Other Agent Skills-compatible harnesses

Copy the complete `aws-cli` directory into the harness's documented personal or project skill directory. The harness must support a `SKILL.md` entry point and preserve access to sibling files under `references/`. If it does not automatically scan skills, configure its skill search path to the installed directory.

This package follows the portable [Agent Skills format](https://agentskills.io).

## Use the skill

Example requests:

```text
Use the aws-cli skill to install AWS CLI v2 and sign me in to eu-west-1.
Set up AWS Agent Toolkit for this project without overwriting my existing agent rules.
Diagnose why aws agent-toolkit list-available-skills is failing.
```

The skill covers AWS CLI and Agent Toolkit setup only. It does not authorize an agent to create, modify, or delete AWS resources.

## Kimi WebBridge examples

Example requests:

```text
Use the kimi-webbridge skill to search the web in my browser and summarize the top results.
Use Kimi WebBridge to open this dashboard, take a screenshot, and tell me what is visible.
Use $kimi-webbridge to interact with the webpage I already have open.
```

The skill controls a local browser through Kimi WebBridge. It does not bypass captchas, trusted-click checks, or user approval for sensitive account actions.

## Add another CLI skill

Keep each tool in a separate, self-contained directory named after the skill. Include a concise `SKILL.md`, add `references/` only for details loaded on demand, and add scripts only when deterministic automation is necessary. Do not make one skill depend on files inside another skill.
