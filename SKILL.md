---
name: gstack-browse
description: Fast headless browser powered by gstack browse (Bun + Playwright). Navigate, read, interact, screenshot, PDF, fill forms, scrape data, diff pages, and inspect any website. Persistent browser session with sub-second latency for chained commands. Use when asked to open a URL, test a site, scrape data, fill a form, take a screenshot, save a page as PDF, verify a deployment, dogfood a user flow, or automate browser interactions. Replaces manual web_fetch for JavaScript-heavy or login-required pages.
---

# gstack-browse

Headless browser with persistent state and sub-second command latency. Built on Playwright + Bun, compiled as native binary.

## Quick Reference

All commands go through the `gb` wrapper script:

```bash
# Location
scripts/gb <command> [args]
# Or install to PATH:
ln -sf /home/ubuntu/.openclaw/workspace/skills/gstack-browse/scripts/gb /usr/local/bin/gb
```

### Most Used

| Command | What it does |
|---------|-------------|
| `gb open <url>` | Navigate + interactive snapshot (@ref elements) |
| `gb read <url>` | Navigate + extract visible text |
| `gb shot <url> [path]` | Navigate + screenshot (default /tmp/gstack_screenshot.png) |
| `gb pdf <url> [path]` | Navigate + save as PDF (default /tmp/gstack_page.pdf) |

### Navigation

`goto <url>`, `back`, `forward`, `reload`, `url`

### Reading Page Content

| Command | Output |
|---------|--------|
| `text` | All visible text |
| `html [selector]` | Raw HTML (optionally scoped) |
| `links` | All links with href and text |
| `forms` | Form fields and values |
| `accessibility` | Accessibility tree |

### Interaction

| Command | Usage |
|---------|-------|
| `click <sel>` | Click an element (CSS selector or @ref) |
| `fill <sel> <value>` | Fill an input field |
| `select <sel> <value>` | Select dropdown option |
| `type <text>` | Type into focused element |
| `press <key>` | Press a key (Enter, Tab, Escape…) |
| `hover <sel>` | Hover over element |
| `scroll [sel]` | Scroll page or element |
| `upload <sel> <file>` | Upload file(s) |
| `wait <sel>` | Wait for element to appear |
| `wait --networkidle` | Wait for network to settle |
| `viewport <WxH>` | Set viewport size |
| `cookie <name>=<value>` | Set cookie |
| `header <name>:<value>` | Set request header |
| `dialog-accept [text]` | Accept JS dialog |
| `cleanup [--ads] [--cookies]` | Remove ads/cookies/sticky elements |

### Snapshot System

The `snapshot` command is the killer feature — it returns a compact, interactive DOM tree with `@ref` IDs:

```bash
gb snapshot -i          # Interactive mode (shows @ref IDs)
gb snapshot -c          # Compact mode (minimal output)
gb snapshot -s "div.content"  # Scope to selector
gb snapshot -a          # Annotated (with computed styles)
gb snapshot -d 3        # Depth limit 3
gb snapshot -D          # Diff from previous snapshot
```

Use `@ref` IDs in all other commands instead of CSS selectors:
```bash
gb click @e5           # Click the 5th element from snapshot
gb fill @e3 "hello"    # Fill the 3rd element
```

### Visual

| Command | Usage |
|---------|-------|
| `screenshot [path]` | Full page screenshot |
| `screenshot --viewport` | Viewport-only screenshot |
| `screenshot @e5` | Screenshot specific element |
| `pdf [path]` | Save page as PDF |
| `responsive <prefix>` | Screenshot at multiple viewports |
| `diff <url1> <url2>` | Visual diff two pages |
| `prettyscreenshot [path]` | Cleaned-up screenshot (hide sticky, remove ads) |

### Inspection

| Command | Output |
|---------|--------|
| `js <expr>` | Execute JavaScript |
| `eval <file>` | Execute JS file |
| `css <sel> <prop>` | Get computed CSS value |
| `attrs <sel>` | Get element attributes |
| `console [--errors]` | Read console output |
| `network` | Read network requests |
| `cookies` | List all cookies |
| `perf` | Performance metrics |
| `inspect [sel]` | Detailed element info |

### Tabs & State

`tabs`, `newtab [url]`, `tab <id>`, `closetab`, `state save|load <name>`

## Architecture Notes

- **Persistent session**: Browser stays alive between commands (no cold start)
- **Server model**: `browse` starts a long-lived Playwright server; all commands are client requests
- **Auto-sandbox**: Wrapper detects container environments and sets `CI=true` for `--no-sandbox`
- **Source**: `/tmp/gstack/browse/` (compiled from TypeScript via Bun)

## Troubleshooting

- **Sandbox error**: Ensure `CI=true` or `CONTAINER=true` is set (wrapper handles this)
- **Browser not found**: Run `gb install` to build from source
- **Timeout**: Use `wait --networkidle` before reading dynamic content
- **Snapshot empty**: Page may need `wait <selector>` first (SPA rendering)
