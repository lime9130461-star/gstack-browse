# gstack-browse

Fast headless browser skill for AI agents, powered by [gstack](https://github.com/garrytan/gstack) (Bun + Playwright).

## Features

- **Sub-second latency** — persistent browser session, no cold starts
- **@ref system** — snapshot returns `@e1 @e2...` references for easy interaction
- **Auto sandbox detection** — works in containers out of the box
- **Rich CLI** — navigate, read, click, fill, screenshot, PDF, JS execution, tabs

## Quick Start

```bash
# Install gstack browse binary
./scripts/gb install

# Link to PATH
ln -sf $(pwd)/scripts/gb /usr/local/bin/gb

# Use
gb open https://example.com      # Navigate + interactive snapshot
gb read https://example.com      # Navigate + extract text
gb shot https://example.com      # Navigate + screenshot
gb pdf https://example.com       # Navigate + save as PDF
```

## Requirements

- [Bun](https://bun.sh/) or Node.js (for building from source)
- [Playwright Chromium](https://playwright.dev/) (auto-installed)

## License

MIT
