---
description: Take a screenshot of the current page or an element
argument-hint: "[optional element description]"
---

> If you need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

# Screenshot

Capture a visual screenshot of the current page (or a specific element) for
the user to review.

## Instructions

1. If no browser session is open yet, ask for a URL and `browser_navigate`
   first.
2. If the user wants the whole page, call `browser_take_screenshot` with
   `fullPage: true` for the entire scrollable page, or omit it for just the
   visible viewport.
3. If the user wants a specific element, first `browser_snapshot` (or
   `browser_find`) to get its ref, then pass that as `target`/`element` to
   `browser_take_screenshot`.
4. Note that a screenshot is for **visual confirmation only** — to act on
   elements afterward, use `browser_snapshot`, not the screenshot.
