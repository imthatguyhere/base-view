# Base View — Project Instructions

A single-file, static HTML page (`index.html`) with inline CSS and JavaScript. It takes a base64-encoded image (any format) from the URL itself and displays it full size on the page. No server code.

## Project Constraints

- **Target runtime:** any static host (shared hosting, GitHub Pages, or `file://`). No PHP, no backend, no build step, no bundler, no npm dependencies, no CDN or external assets.
- **Single entry point:** `index.html`, with inline `<style>` and `<script>`. Keep it dependency-free, plain ES2017+ that runs in current evergreen browsers.
- **Input:** the base64 payload comes from the URL. Read `location.hash` first (`index.html#<base64>`; fragments never reach the server and avoid server URL length limits), then fall back to the query string (`index.html?d=<base64>`). Accept standard and URL-safe base64 (`-`/`_`), missing padding, `+` turned into a space by URL decoding, whitespace, and an optional `data:image/...;base64,` prefix.
- **Format detection:** decode with `atob` into bytes and detect the real image type from magic bytes (PNG, JPEG, GIF, WebP, BMP, ICO, AVIF, SVG). Never trust a declared MIME type.
- **Input limit:** reject payloads longer than 200,000 characters (a named constant, e.g. `MAX_INPUT_CHARS = 200000`) with a clear error, before decoding.
- **Output:** the image in an `<img>`, using a `Blob` URL or a `data:` URI with the detected MIME type. Default view is full (natural) size; if the image is larger than the viewport, default to fit-to-screen instead (preserve aspect ratio). A button fixed in the top right toggles between full size and fit to screen, and is hidden when the image already fits the viewport. Re-evaluate on window resize.
- **Style:** dark purple page background (e.g. `#1a0b2e`), with a button and error text that stay readable on it.
- **Safety:** only ever render via `<img>` (scripts in SVG do not run there). Never use `innerHTML` with input-derived text; use `textContent` for error messages. Never navigate to or `document.write` user-supplied data. Show a clear, plain message for missing or invalid input.
- **Limitations to document:** browser/app URL length limits (fragments are far more generous than query strings), and that JavaScript must be enabled.

## Comment Style

Use JSDoc for all functions and constants where appropriate. Use `//=--` for single-line comments that are not JSDoc. In HTML and CSS, use standard comment syntax.

## GitHub AI Instructions

This repo has additional AI instructions under [.github/instructions/](.github/instructions/) that apply to every change (`applyTo: "*"`). Always follow these in addition to this file:

- [dependencies.instructions.md](.github/instructions/dependencies.instructions.md) — Prefer zero dependencies. If one is ever added, use the latest stable version from the official source; no outdated, deprecated, prerelease, or unmaintained versions unless the user requests it or compatibility requires it. Document the reason when the latest stable can't be used.
- [documentation.instructions.md](.github/instructions/documentation.instructions.md) — Keep `README.md` and `FUNCTIONALITY.md` synchronized with source changes (user-facing behavior, URL formats, supported formats, limits, hosting notes, internal functions and data flow). Update docs in the same change as `index.html`; if none are needed, say why in the final response.
- [testing.instructions.md](.github/instructions/testing.instructions.md) — Safe to run locally. Serve the folder with a static server and verify in a browser; never test with hostile payloads against public hosts.

If any file is added to or changed within `.github/instructions/`, re-read it and treat it as authoritative for this repo going forward.
