---
description: Close the current browser tab/session
---

> If you need to check which tools are connected, see [CONNECTORS.md](../CONNECTORS.md).

# Close Browser

End the current browser session.

## Instructions

1. If multiple tabs are open, call `browser_tabs` with `action: "list"` to
   check, and close the relevant one(s) via `action: "close"`.
2. Otherwise call `browser_close` to close the page/session outright.
