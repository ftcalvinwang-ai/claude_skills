---
name: agent-browser
description: |
  Browser automation skill using agent-browser CLI. Navigate, snapshot, click, fill forms, 
  extract data, take screenshots, record videos, and automate web workflows.
  
  **Quick Start:**
  - Open a page: browser open https://example.com
  - Take snapshot: browser snapshot
  - Click element: browser click @ref
  - Fill input: browser fill @ref "text"
  
  **Core Commands:**
  - Navigation: open, back, forward, reload, close
  - Snapshot: snapshot, snapshot -i (interactive only)
  - Interactions: click, fill, type, press, hover, scroll
  - Information: get text, get html, get attr, get title
  - Screenshots: screenshot, screenshot --full
  - PDF: pdf output.pdf
  - Video: record start, record stop
  - Wait: wait @ref, wait 2000, wait --text "Success"
  
allowed-tools: Bash
---

# Agent Browser

Browser automation using the `agent-browser` CLI.

## Installation

### npm (recommended)

```bash
npm install -g agent-browser
agent-browser install
```

### From Source

```bash
git clone https://github.com/vercel-labs/agent-browser
cd agent-browser
pnpm install
pnpm build
agent-browser install
```

## Quick Start

```bash
agent-browser open <url>          # Navigate to page
agent-browser snapshot -i         # Get interactive elements with refs
agent-browser click @e1           # Click element by ref
agent-browser fill @e2 "text"     # Fill input by ref
agent-browser close               # Close browser
```

## Core Workflow

1. **Navigate**: `agent-browser open`
2. **Snapshot**: `agent-browser snapshot -i` (returns elements with refs like @e1, @e2)
3. **Interact** using refs from the snapshot
4. **Re-snapshot** after navigation or significant DOM changes

## Commands

### Navigation

| Command | Description |
|---------|-------------|
| `open <url>` | Navigate to URL |
| `back` | Go back |
| `forward` | Go forward |
| `reload` | Reload page |
| `close` | Close browser |

### Snapshot (Page Analysis)

| Command | Description |
|---------|-------------|
| `snapshot` | Full accessibility tree |
| `snapshot -i` | Interactive elements only (recommended) |
| `snapshot -c` | Compact output |
| `snapshot -d 3` | Limit depth to 3 |
| `snapshot -s "#main"` | Scope to CSS selector |

### Interactions (use @refs from snapshot)

| Command | Description |
|---------|-------------|
| `click @e1` | Click |
| `dblclick @e1` | Double-click |
| `focus @e1` | Focus element |
| `fill @e2 "text"` | Clear and type |
| `type @e2 "text"` | Type without clearing |
| `press Enter` | Press key |
| `press Control+a` | Key combination |
| `hover @e1` | Hover |
| `check @e1` | Check checkbox |
| `uncheck @e1` | Uncheck checkbox |
| `select @e1 "value"` | Select dropdown |
| `scroll down 500` | Scroll page |
| `scrollintoview @e1` | Scroll element into view |
| `drag @e1 @e2` | Drag and drop |
| `upload @e1 file.pdf` | Upload files |

### Get Information

| Command | Description |
|---------|-------------|
| `get text @e1` | Get element text |
| `get html @e1` | Get innerHTML |
| `get value @e1` | Get input value |
| `get attr @e1 href` | Get attribute |
| `get title` | Get page title |
| `get url` | Get current URL |
| `get count ".item"` | Count matching elements |
| `get box @e1` | Get bounding box |

### Check State

| Command | Description |
|---------|-------------|
| `is visible @e1` | Check if visible |
| `is enabled @e1` | Check if enabled |
| `is checked @e1` | Check if checked |

### Screenshots & PDF

| Command | Description |
|---------|-------------|
| `screenshot` | Screenshot to stdout |
| `screenshot path.png` | Save to file |
| `screenshot --full` | Full page |
| `pdf output.pdf` | Save as PDF |

### Video Recording

| Command | Description |
|---------|-------------|
| `record start ./demo.webm` | Start recording |
| `record stop` | Stop and save video |
| `record restart ./take2.webm` | Stop current + start new |

### Wait

| Command | Description |
|---------|-------------|
| `wait @e1` | Wait for element |
| `wait 2000` | Wait milliseconds |
| `wait --text "Success"` | Wait for text |
| `wait --url "/dashboard"` | Wait for URL pattern |
| `wait --load networkidle` | Wait for network idle |
| `wait --fn "window.ready"` | Wait for JS condition |

### Mouse Control

| Command | Description |
|---------|-------------|
| `mouse move 100 200` | Move mouse |
| `mouse down left` | Press button |
| `mouse up left` | Release button |
| `mouse wheel 100` | Scroll wheel |

### Semantic Locators (alternative to refs)

| Command | Description |
|---------|-------------|
| `find role button click --name "Submit"` | Find by role |
| `find text "Sign In" click` | Find by text |
| `find label "Email" fill "user@test.com"` | Find by label |
| `find first ".item" click` | Find first matching |
| `find nth 2 "a" text` | Find nth matching |

### Browser Settings

| Command | Description |
|---------|-------------|
| `set viewport 1920 1080` | Set viewport size |
| `set device "iPhone 14"` | Emulate device |
| `set geo 37.7749 -122.4194` | Set geolocation |
| `set offline on` | Toggle offline mode |
| `set headers '{"X-Key":"v"}'` | Extra HTTP headers |
| `set credentials user pass` | HTTP basic auth |
| `set media dark` | Emulate color scheme |

### Cookies & Storage

| Command | Description |
|---------|-------------|
| `cookies` | Get all cookies |
| `cookies set name value` | Set cookie |
| `cookies clear` | Clear cookies |
| `storage local` | Get all localStorage |
| `storage local key` | Get specific key |
| `storage local set k v` | Set value |
| `storage local clear` | Clear all |

### Network

| Command | Description |
|---------|-------------|
| `network route <url>` | Intercept requests |
| `network route <url> --abort` | Block requests |
| `network route <url> --body '{}'` | Mock response |
| `network unroute [url]` | Remove routes |
| `network requests` | View tracked requests |
| `network requests --filter api` | Filter requests |

### Tabs & Windows

| Command | Description |
|---------|-------------|
| `tab` | List tabs |
| `tab new [url]` | New tab |
| `tab 2` | Switch to tab |
| `tab close` | Close tab |
| `window new` | New window |

### Frames

| Command | Description |
|---------|-------------|
| `frame "#iframe"` | Switch to iframe |
| `frame main` | Back to main frame |

### Dialogs

| Command | Description |
|---------|-------------|
| `dialog accept [text]` | Accept dialog |
| `dialog dismiss` | Dismiss dialog |

### JavaScript

| Command | Description |
|---------|-------------|
| `eval "document.title"` | Run JavaScript |

### State Management

| Command | Description |
|---------|-------------|
| `state save auth.json` | Save session state |
| `state load auth.json` | Load saved state |

## Examples

### Form Submission

```bash
agent-browser open https://example.com/form
agent-browser snapshot -i
# Output shows: textbox "Email" [ref=e1], textbox "Password" [ref=e2], button "Submit" [ref=e3]

agent-browser fill @e1 "user@example.com"
agent-browser fill @e2 "password123"
agent-browser click @e3
agent-browser wait --load networkidle
agent-browser snapshot -i  # Check result
```

### Authentication with Saved State

```bash
# Login once
agent-browser open https://app.example.com/login
agent-browser snapshot -i
agent-browser fill @e1 "username"
agent-browser fill @e2 "password"
agent-browser click @e3
agent-browser wait --url "/dashboard"
agent-browser state save auth.json

# Later sessions: load saved state
agent-browser state load auth.json
agent-browser open https://app.example.com/dashboard
```

### Sessions (Parallel Browsers)

```bash
agent-browser --session test1 open site-a.com
agent-browser --session test2 open site-b.com
agent-browser session list
```

## JSON Output

Add `--json` for machine-readable output:

```bash
agent-browser snapshot -i --json
agent-browser get text @e1 --json
```

## Debugging

```bash
agent-browser open example.com --headed  # Show browser window
agent-browser console                    # View console messages
agent-browser console --clear            # Clear console
agent-browser errors                     # View page errors
agent-browser highlight @e1              # Highlight element
agent-browser trace start                # Start recording trace
agent-browser trace stop trace.zip       # Stop and save trace
```

## Options

- `--session` - Uses an isolated session
- `--json` - Provides JSON output
- `--full` - Takes a full page screenshot
- `--headed` - Shows the browser window
- `--timeout` - Sets the command timeout in milliseconds
- `--cdp` - Connects via Chrome DevTools Protocol

## Notes

- Refs are stable per page load but change on navigation
- Always snapshot after navigation to get new refs
- Use `fill` instead of `type` for input fields to ensure existing text is cleared

## Reporting Issues

- Skill issues: [https://github.com/TheSethRose/Agent-Browser-CLI](https://github.com/TheSethRose/Agent-Browser-CLI)
- agent-browser CLI issues: [https://github.com/vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)
