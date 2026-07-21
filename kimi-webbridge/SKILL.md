---
name: kimi-webbridge
description: Control the user's real browser through the local Kimi WebBridge daemon. Use when an AI agent needs to open URLs, perform web searches, read webpages through the accessibility tree, click or fill page controls, use the user's existing browser login sessions, capture screenshots/PDFs, inspect network traffic, upload files, or automate browser tasks. Also use when the user mentions Kimi WebBridge, browser control, webpage interaction, opening a URL in their browser, scraping visible web content, or taking a browser screenshot.
---

# Kimi WebBridge

Use Kimi WebBridge to control the user's real browser via the local daemon at `http://127.0.0.1:10086`. The browser extension handles tabs and page interaction; the agent sends JSON commands to the daemon.

## Operating Rules

- Use one top-level `session` name for the whole user task. Name it after the task, not the website.
- On the first `navigate`, include `newTab:true` and a short human-readable `group_title`.
- Tell the user once that the opened pages are grouped under that title and that you will close them whenever they ask.
- Do not close tabs or sessions unless the user asks, except for temporary throwaway tabs you clearly created for validation.
- Prefer `snapshot` for reading pages and locating clickable elements. Use returned `@e` refs for `click` and `fill`.
- Use `evaluate` only when `snapshot` does not expose what you need, when extracting attributes such as links, or when a compact DOM query is more reliable.
- Keep `evaluate` results compact. Return `JSON.stringify(data)`, not pretty-printed JSON.
- Wrap repeated JavaScript in an IIFE so variable declarations do not collide across calls.
- If a site blocks synthetic interaction through `event.isTrusted`, tell the user manual interaction is needed unless the task explicitly calls for low-level CDP input.

## Command Format

Every request is a JSON object with:

```json
{"action":"navigate","args":{"url":"https://example.com","newTab":true,"group_title":"Example research"},"session":"example-research"}
```

Send it to:

```text
POST http://127.0.0.1:10086/command
Content-Type: application/json
```

On macOS or Linux, inline JSON is acceptable:

```bash
curl -s -X POST http://127.0.0.1:10086/command \
  -H 'Content-Type: application/json' \
  -d '{"action":"snapshot","args":{},"session":"example-research"}'
```

On Windows PowerShell, always send JSON from a uniquely named file and use `curl.exe`:

```powershell
curl.exe -s -X POST http://127.0.0.1:10086/command -H "Content-Type: application/json" --data-binary "@$env:TEMP\webbridge-req-<unique>.json"
```

Do not use bare `curl` in PowerShell because it can resolve to `Invoke-WebRequest`. Do not use `echo` or shell heredocs to create request bodies when non-ASCII text is involved; use a file-write mechanism that preserves UTF-8. Delete temporary request files after the command returns.

## Core Actions

| Action | Args | Use |
| --- | --- | --- |
| `navigate` | `url`, `newTab`, `group_title` | Open or move the current session tab to a URL. |
| `find_tab` | `url`, `active` | Re-select a session tab, or borrow the user's active tab with `active:true`. |
| `snapshot` | none | Read the current page as an accessibility tree with stable `@e` refs. |
| `click` | `selector` | Click an `@e` ref or CSS selector. |
| `fill` | `selector`, `value` | Replace text in inputs, textareas, or contenteditable editors. |
| `evaluate` | `code` | Run JavaScript in the top frame. Supports async code. |
| `cdp` | `method`, `params` | Use Chrome DevTools Protocol for low-level needs. |
| `screenshot` | `format`, `quality`, `selector`, `path` | Save a screenshot and return a local file path. |
| `save_as_pdf` | `paper_format`, `landscape`, `scale`, `print_background`, `path` | Save the current page as a PDF. |
| `network` | `cmd`, `filter`, `requestId` | Start, stop, list, or inspect captured network requests. |
| `upload` | `selector`, `files` | Upload local files through a file input. |
| `list_tabs` | none | Inspect tabs opened by the session. |
| `close_tab` | none | Close the current session tab. |
| `close_session` | none | Close every tab in the session. Use only when requested. |

## Common Workflow

1. Pick a stable session id such as `phone-comparison` or `invoice-portal`.
2. Navigate to the first page with `newTab:true` and `group_title`.
3. Run `snapshot` and inspect roles, names, and `@e` refs.
4. Use `click` and `fill` with `@e` refs for normal page interaction.
5. Use `evaluate` for structured extraction, link URLs, scrolling, or elements not represented in the snapshot.
6. Summarize findings with source URLs from `navigate`, `snapshot`, or extracted anchors.
7. Close the session only if the user asks.

## Startup and Recovery

If the daemon is unreachable, start it and retry once:

```bash
~/.kimi-webbridge/bin/kimi-webbridge start
```

```powershell
& "$env:USERPROFILE\.kimi-webbridge\bin\kimi-webbridge.exe" start
```

If the executable is on PATH, this is enough:

```bash
kimi-webbridge start
```

For stale PID files, log rotation failures, extension mismatch messages, or deeper daemon operations, read [references/operations.md](references/operations.md). Never run `stop`, `restart`, or `uninstall` automatically; those can interrupt the user's active browser automation.

## Page Reading and Extraction

Use `snapshot` first. It gives accessible names, roles, and stable refs such as `@e12`.

For link extraction, use compact JavaScript:

```json
{"action":"evaluate","args":{"code":"(()=>JSON.stringify([...document.querySelectorAll('a')].slice(0,20).map(a=>({text:a.innerText.trim(),href:a.href}))))()"},"session":"example-research"}
```

For scrolling:

```json
{"action":"evaluate","args":{"code":"(()=>{window.scrollBy(0, window.innerHeight); return 'scrolled';})()"},"session":"example-research"}
```

For forms, use `fill` instead of manual JavaScript assignment so input events fire:

```json
{"action":"fill","args":{"selector":"@e5","value":"search text"},"session":"example-research"}
```

Submit forms by clicking the submit button. If a key event is required:

```json
{"action":"evaluate","args":{"code":"(()=>{document.activeElement.dispatchEvent(new KeyboardEvent('keydown',{key:'Enter',bubbles:true})); return 'sent';})()"},"session":"example-research"}
```

## Screenshots and PDFs

The daemon returns a local file path, not image bytes. Open the returned path with the available image or file-reading tool if visual inspection is needed.

```json
{"action":"screenshot","args":{"format":"png"},"session":"example-research"}
```

```json
{"action":"save_as_pdf","args":{"paper_format":"letter","print_background":true},"session":"example-research"}
```

Use a unique caller-supplied `path` when saving artifacts into the workspace. Avoid overwriting existing user files.

## Limitations

- Commands operate on the top frame. For cross-origin iframes, navigate directly to the iframe URL when possible.
- Some sites reject synthetic clicks or fills. Report the limitation and ask the user to complete the blocked action manually.
- Captchas, banking flows, and high-risk account actions usually require user control.
- If the daemon says the browser extension must be updated, stop troubleshooting and direct the user to `https://www.kimi.com/features/webbridge`.
