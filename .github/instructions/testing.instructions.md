---
description: always
applyTo: "*"
---

# Testing Instructions

Base View is a single static HTML file. It is safe to run on the development machine.

- Serve locally with any static server (e.g. `python -m http.server 8000`), then open `http://localhost:8000/index.html#<base64>` and `http://localhost:8000/index.html?d=<base64>`. Opening the file directly via `file://` should also work.
- Syntax-check the inline script after changes (e.g. extract it to a temp file and run `node --check`, or check the browser console for errors).
- Test at least: PNG, JPEG, GIF, WebP, SVG, AVIF, URL-safe base64, missing padding, `data:` URI prefix, fragment vs query string input, empty/missing input, invalid base64, non-image bytes, and a very large payload.
- Confirm an SVG containing a `<script>` does not execute and that error text is never interpreted as HTML.
- Do not target public or third-party hosts with hostile or oversized payloads.
- Do not rely on anything beyond a static host: no server code, build tools, or external network assets.
- If a check cannot be run locally (e.g. host- or app-specific URL length limits), tell the user exactly what to test.
