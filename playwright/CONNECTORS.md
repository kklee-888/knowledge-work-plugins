# Connectors

## Local MCP Server

This plugin uses a **local MCP server** instead of a remote connector. The
Playwright server runs on your machine via `npx` and drives a real,
locally-launched browser.

| Category | Server | How it runs |
|----------|--------|-------------|
| Browser automation | [`@playwright/mcp`](https://github.com/microsoft/playwright-mcp) | Local stdio via `npx` (auto-installed) |

### Requirements
- Node.js >= 18
- No API keys or authentication needed
- First run downloads the server package and a Chromium browser via `npx`
  — allow a moment for that on first use
