---
description: Navigate to a URL and capture a snapshot of the page
argument-hint: "[url]"
---

> If you need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

# Open Page

Navigate the browser to a URL and capture an accessibility snapshot so you
can see and act on what's there.

## Instructions

1. If the user provides a URL, call `browser_navigate` with it. If it's not
   a full URL, ask for one or infer `https://` as needed.
2. Call `browser_snapshot` to capture the page structure.
3. Summarize what's on the page (headings, main interactive elements) and
   ask what the user wants to do next — click something, fill a form, take
   a screenshot, etc.

## When NOT to use this

If the user just wants the text content of a public, static page, a fetch
tool is faster than launching a browser session.
