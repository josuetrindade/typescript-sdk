---
'@modelcontextprotocol/client': patch
---

Handle HTTP 404 and 406 responses gracefully alongside 405 when opening or resuming the GET SSE stream in `StreamableHTTPClientTransport`, allowing clients to continue using POST communication against servers that do not expose a GET SSE endpoint or reject `Accept: text/event-stream`.
