# Install AWS CLI v2 on Windows

Use this guide only after identifying the platform as Windows.

## Preflight

1. Confirm the command shell is PowerShell rather than Command Prompt.
2. Verify PowerShell can reach `https://awscli.amazonaws.com`.
3. Explain that the next command downloads and executes the official AWS CLI v2 PowerShell installer.
4. Obtain any execution or network approval required by the active harness.

## Install

Run in PowerShell:

```powershell
irm 'https://awscli.amazonaws.com/v2/install.ps1' | iex
```

Use the default user-local installation. Use a system installation only when the user explicitly requests it and an elevated PowerShell session is available.

## Verify

Run:

```powershell
aws --version
```

If `aws` is not found after a successful installer run, restart PowerShell so the MSI PATH change takes effect, then retry. Continue only when the command exits successfully and identifies AWS CLI v2.
