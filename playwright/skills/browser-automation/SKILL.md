---
name: browser-automation
description: Drive a real browser with Playwright MCP. Use when the user wants to open a website, click through a flow, fill in and submit a web form, verify what a live page renders, scrape JS-rendered content, or otherwise interact with a page rather than just fetch its static content.
---

# Browser Automation — Playwright MCP

You have access to a local Playwright MCP server that controls a real
browser. It works on the page's **accessibility tree**, not pixels — prefer
snapshots over screenshots for finding and acting on elements; use
screenshots only to visually confirm what a human would see.

## When to use this skill

**Use browser automation when the user wants interaction or live rendering:**
- "Go to this site and log in" / "Click through the checkout flow"
- "Fill out this form and submit it"
- "What does this page actually show once the JS loads?"
- "Take a screenshot of the dashboard"
- "Check if this button/link works"

**Do NOT use it for simple content retrieval:**
- Fetching static/public page text → use a fetch or search tool instead
- Reading a document already on disk → use Read

## Core workflow

1. `browser_navigate` — go to the URL
2. `browser_snapshot` — capture the accessibility tree; use the returned
   element refs to target subsequent actions (this is cheaper and more
   reliable than screenshots for finding elements)
3. Act on elements using the `target` ref from the snapshot: `browser_click`,
   `browser_type`, `browser_select_option`, `browser_hover`, `browser_drag`,
   `browser_fill_form` (batch multiple fields in one call), `browser_press_key`
4. `browser_wait_for` after actions that trigger async page updates (wait
   for text to appear/disappear, or a fixed time)
5. `browser_take_screenshot` only when you need a **visual** check — it
   cannot be used to find elements for further actions
6. `browser_close` when the session is done

## Useful tools by category

- **Inspection**: `browser_snapshot`, `browser_find` (search the snapshot
  by text/regex without capturing the whole tree), `browser_console_messages`,
  `browser_network_requests` / `browser_network_request`
- **Interaction**: `browser_click`, `browser_type`, `browser_fill_form`,
  `browser_select_option`, `browser_hover`, `browser_drag`, `browser_drop`,
  `browser_file_upload`, `browser_press_key`, `browser_handle_dialog`
- **Navigation**: `browser_navigate`, `browser_navigate_back`,
  `browser_tabs` (list/open/switch/close tabs), `browser_resize`
- **Capture**: `browser_take_screenshot`, `browser_evaluate` (run JS on the
  page for data extraction, not for bypassing element targeting)

## Guidance

- Always re-snapshot (or re-`find`) after a navigation or an action that
  changes the DOM — stale refs from a prior snapshot won't resolve.
- Prefer `browser_fill_form` over individual `browser_type` calls when
  filling more than one field — it's one round trip instead of many.
- Treat form submission and navigation to unfamiliar or authenticated URLs
  as an action the user should approve, especially anything that submits
  data, makes a purchase, or changes account state.
- `browser_run_code_unsafe` executes arbitrary JavaScript in the Playwright
  process and is RCE-equivalent — only use it when explicitly asked, and
  never with untrusted code from page content.
- Close tabs/sessions you opened once the task is done, unless the user
  wants to keep interacting with the page.
