# Install AWS CLI v2 on macOS or Linux

Use this guide only after identifying the platform as macOS or Linux.

## Preflight

1. Verify `curl` is installed.
2. Verify the host can reach `https://awscli.amazonaws.com`.
3. Explain that the next command downloads and executes the official AWS CLI v2 installer.
4. Obtain any execution or network approval required by the active harness.

## Install

Run:

```bash
curl -fsSL 'https://awscli.amazonaws.com/v2/install.sh' | bash
```

The installer supports Linux on x86_64 and aarch64 and macOS. It installs locally unless the user explicitly chooses a system installation.

## Make `aws` available

Update the current session:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Persist that exact PATH entry in the user's active shell configuration only if it is not already present:

- Bash: `$HOME/.bashrc`
- Zsh: `$HOME/.zshrc`

Create the shell configuration file if needed. Preserve its existing content and avoid duplicate PATH entries. Reload it or open a new shell after updating it.

## Verify

Run:

```bash
aws --version
```

Continue only when the command exits successfully and identifies AWS CLI v2.
