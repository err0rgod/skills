# Install AWS Experience Rules

Retrieve the complete official rules file from:

`https://raw.githubusercontent.com/aws/agent-toolkit-for-aws/refs/heads/main/rules/aws-agent-rules.md`

Read the downloaded content before writing it. Choose the target for the active harness:

| Harness | Project instruction target |
| --- | --- |
| Claude Code | `CLAUDE.md` in the project root |
| Codex | `AGENTS.md` in the project root |
| Cursor | `.cursor/rules/aws-agent-rules.mdc` |
| Kiro | `.kiro/steering/aws-agent-rules.md` |

For an unknown harness, ask the user for its project instruction or rules location.

## Preserve existing instructions

1. Resolve and inspect the target path before writing.
2. Create the parent directory when it does not exist.
3. If the target is absent, create it with the retrieved rules.
4. If the target already contains the same AWS rules, make no change.
5. If the target contains unrelated instructions, preserve them and append the AWS rules under a clearly labeled `AWS Agent Toolkit rules` section.
6. Do not replace, truncate, or silently reorganize existing project instructions.

After writing, read the target again and verify that both the prior instructions and the AWS rules are present. If the harness does not recognize the file, verify its documented path and filename before retrying.
