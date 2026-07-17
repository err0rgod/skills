# Troubleshoot AWS CLI and Agent Toolkit Setup

Apply only the recovery matching the observed error. Retry the failed step and verify it before continuing.

## Platform detection

| Symptom | Resolution |
| --- | --- |
| The operating system cannot be determined | Ask the user whether they use macOS, Linux, or Windows. |

## macOS and Linux installer

| Symptom | Resolution |
| --- | --- |
| `curl: command not found` | Install `curl` with the platform package manager, then retry. |
| `curl` exits nonzero, including status 22 | Verify internet and HTTP access to the official installer URL. |
| Missing `unzip` or `pkgutil` | Install the dependency named by the installer, then retry. |
| Unsupported OS or architecture | Explain that the prebuilt installer does not support this system and stop. |
| musl-based Linux such as Alpine | Explain that the prebuilt binary is unsupported and direct the user to a source installation. |
| `--system requires root` | Retry without `--system`, or use `sudo` only if the user requested a system installation. |
| Post-install check or `aws --version` fails | Put `$HOME/.local/bin` on PATH and retry. |
| PATH warning | Add `$HOME/.local/bin` to the correct shell configuration and open a new shell. |
| Permission denied while updating shell configuration | Inspect ownership and permissions; fix only the specific file with user approval. |
| Shell configuration file is missing | Create the expected `.bashrc` or `.zshrc`, preserving the selected shell. |
| Duplicate PATH entries | Keep one exact entry; do not make unrelated shell configuration changes. |

## Windows installer

| Symptom | Resolution |
| --- | --- |
| `irm` or `iex` is not recognized | Open PowerShell instead of Command Prompt and retry. |
| Download or network failure | Verify internet and firewall access to the official installer URL. |
| `-System` requires administrator privileges | Retry without `-System`, or use an elevated PowerShell only if the user requested it. |
| `msiexec` fails | Report the exit code, check for another installer, and direct the user to Windows Event Log details. |
| Post-install check fails | Restart PowerShell so PATH changes take effect, then retry. |
| `LOCALAPPDATA` is not set | Restore that environment variable or use a user-approved system installation. |

## Login and identity verification

| Symptom | Resolution |
| --- | --- |
| Region was not supplied | Ask for the default AWS Region and set it before login. |
| `aws: command not found` | Repair PATH using the platform installation guide. |
| `aws login` exits nonzero | Ask the user to retry and complete browser authentication. |
| Browser does not open | Give the user the URL printed by `aws login` to open manually. |
| `Unable to locate credentials` or `ExpiredToken` | Run `aws login --region <REGION>` again, then retry identity verification. |

## Agent Toolkit configuration

| Symptom | Resolution |
| --- | --- |
| `--yes` is not recognized | Retry `aws configure agent-toolkit --region us-east-1`. |
| Exit code 253 or interactive terminal required | Ask the user to run the interactive command in their terminal and wait for confirmation. |
| Credentials are missing or expired | Repeat browser login with the user's default Region, then retry with `us-east-1`. |
| `agent-toolkit` command is unrecognized | Re-run the official AWS CLI v2 installer to update the CLI, then retry. |
| Skill listing fails in another Region | Retry `aws agent-toolkit list-available-skills --region us-east-1`. |

## AWS rules integration

| Symptom | Resolution |
| --- | --- |
| Rules URL returns 404 or cannot be downloaded | Verify access and check the official AWS Agent Toolkit repository for the current path. |
| Target file cannot be written | Verify the exact target and permissions; do not overwrite through elevation without approval. |
| Harness does not recognize the file | Verify the harness-specific instruction path and restart or start a new session. |
| Harness is unknown | Ask the user where that harness loads project rules. |

For an error not listed here, report the complete error output and stop. Do not guess or continue to later steps.
