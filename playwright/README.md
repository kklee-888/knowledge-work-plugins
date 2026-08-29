# Playwright Plugin

Automate and inspect real web pages using [Playwright MCP](https://github.com/microsoft/playwright-mcp)
— Microsoft's Model Context Protocol server for browser automation. Navigate
sites, click and fill in forms, read structured accessibility snapshots, and
capture screenshots, all driven by Claude.

## What It Does

- **Navigate & inspect** — open a URL, capture an accessibility snapshot of
  the page (preferred over screenshots for finding and acting on elements)
- **Interact** — click, type, hover, drag, select options, upload files,
  handle dialogs, and fill out multi-field forms
- **Verify visually** — take screenshots of the page or a specific element
- **Manage tabs** — open, switch, and close browser tabs
- **Inspect network & console** — list requests and console messages for
  debugging

## Commands

| Command | What it does |
|---------|-------------|
| `/playwright:open` | Navigate to a URL and capture a snapshot of the page |
| `/playwright:screenshot` | Take a screenshot of the current page or an element |
| `/playwright:fill-form` | Fill in and submit a web form field-by-field |
| `/playwright:close` | Close the browser tab/session when done |

## How It Works

This plugin runs the official **`@playwright/mcp`** server locally via
`npx` — no API keys or remote services. The server launches a real browser
(Chromium by default) and exposes structured tools that operate on the
page's accessibility tree rather than raw pixels, which makes element
targeting reliable and token-efficient.

## Requirements

- Node.js >= 18
- The `npx` command available on PATH (installs `@playwright/mcp` and its
  bundled browser automatically on first run)

## When to use this vs. other tools

Use this plugin when you need to **drive a real, live browser** — clicking
through a flow, filling in a form, verifying what a page actually renders,
or scraping content that requires JavaScript execution.

If you just need to fetch and read static page content, a lighter-weight
fetch/search tool is usually faster. This plugin is for interactive,
stateful browser sessions.

## Configuration

The bundled `.mcp.json` uses the standard config (`npx @playwright/mcp@latest`
with no flags), which launches a headed, persistent-profile Chromium
session. The upstream server supports many additional flags — headless
mode, a specific browser/channel, an isolated in-memory profile, viewport
size, allowed/blocked origins, and more. See
[microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp#configuration)
for the full list, and add them to the `args` array in `.mcp.json` (e.g.
`"--headless"`, `"--browser=firefox"`, `"--isolated"`).

## Security Note

Playwright MCP gives Claude control of a real browser, including any site
it navigates to and any credentials entered into forms. Review navigation
targets and form submissions before approving them, especially on
authenticated or production sites.
