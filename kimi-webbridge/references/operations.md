# Kimi WebBridge Operations

Load this reference only when the normal `start` and retry flow does not work, when the user asks how to install PATH support, or when the daemon reports an operational error.

## Check Status

```bash
kimi-webbridge status
```

Windows fallback when PATH is not available:

```powershell
& "$env:USERPROFILE\.kimi-webbridge\bin\kimi-webbridge.exe" status
```

If status mentions a PID file but the HTTP probe fails, the daemon may be stale or stuck. Check whether port `10086` is listening before taking further action.

```powershell
Get-NetTCPConnection -LocalPort 10086 -ErrorAction SilentlyContinue | Select-Object LocalAddress,LocalPort,State,OwningProcess
```

## Start the Daemon

```bash
kimi-webbridge start
```

Windows fallback:

```powershell
& "$env:USERPROFILE\.kimi-webbridge\bin\kimi-webbridge.exe" start
```

Starting is safe to run when the daemon is not active. Do not automatically run `stop`, `restart`, or `uninstall`.

## Add to PATH on Windows

Prefer user PATH unless the user explicitly asks for machine/system PATH. A new terminal is required after updating PATH.

```powershell
$dir = "$env:USERPROFILE\.kimi-webbridge\bin"
$path = [Environment]::GetEnvironmentVariable('Path','User')
if (($path -split ';') -notcontains $dir) {
  [Environment]::SetEnvironmentVariable('Path', "$path;$dir", 'User')
}
```

Machine PATH requires an Administrator shell:

```powershell
$dir = "$env:USERPROFILE\.kimi-webbridge\bin"
$path = [Environment]::GetEnvironmentVariable('Path','Machine')
if (($path -split ';') -notcontains $dir) {
  [Environment]::SetEnvironmentVariable('Path', "$path;$dir", 'Machine')
}
```

## Windows Request Files

PowerShell can corrupt inline JSON containing non-ASCII text. Use a unique JSON file per request and post it with `curl.exe`.

```powershell
curl.exe -s -X POST http://127.0.0.1:10086/command -H "Content-Type: application/json" --data-binary "@$env:TEMP\webbridge-req-<unique>.json"
```

Remove temporary request files after each call. Never leave request bodies containing user data on disk.

## Extension Mismatch

If a command returns an error containing `Please update the Kimi WebBridge extension`, tell the user to update the browser extension and retry:

```text
https://www.kimi.com/features/webbridge
```
