# Base View — Outline

## Purpose

A single static HTML page that takes a base64-encoded image (any format) from the URL and displays it full size on the page. No server code.

## Goals

- Drop-in: copy one file (`index.html`) to any static host; also works from `file://`.
- Accept any common image format without the caller declaring its type.
- Fail clearly and safely on bad input.

## Non-Goals

- No uploads, storage, backend, accounts, or analytics.
- No image editing, resizing, or conversion.
- No frameworks, build step, or external assets.

## Requirements

- Current evergreen browser with JavaScript enabled.
- Any static host (or none).

## Usage

- `index.html#<base64>` — preferred. Fragments are never sent to the server and are not subject to server URL limits.
- `index.html?d=<base64>` — fallback when there is no fragment.
- Accepted input variants:
  - Standard and URL-safe base64 (`-` / `_`).
  - Missing padding.
  - `+` converted to a space by URL decoding; stray whitespace.
  - Optional `data:image/...;base64,` prefix.

## Data Flow

1. Read the payload from `location.hash`, else from the `d` query parameter.
2. Strip any `data:` prefix and whitespace; normalize URL-safe characters; restore padding.
3. Decode with `atob` into a byte array; show an error on failure.
4. Detect the real type from magic bytes: PNG, JPEG, GIF, WebP, BMP, ICO, AVIF, SVG.
5. Show an error if the data is not a recognized image.
6. Build a `Blob` (or `data:`) URL with the detected MIME type and set it as the `<img>` source.
7. Pick the initial view: full size if the image fits the viewport, otherwise fit to screen.

Step 2 is preceded by a length check: payloads over 200,000 characters are rejected (`MAX_INPUT_CHARS`).

## Output

- Success: the image on a dark purple background (e.g. `#1a0b2e`).
  - Default: full natural size.
  - If the image is larger than the viewport: fit to screen (aspect ratio preserved).
  - A button fixed in the top right toggles full size / fit to screen. It is hidden when the image already fits the viewport, and the view is re-evaluated on window resize.
- Errors: short plain message (missing input, over the 200,000-character limit, invalid base64, unrecognized image), set via `textContent`.

## Security

- Render only through `<img>`, so SVG scripts do not run.
- Never put input-derived text into `innerHTML`.
- Detect type from content, not from any declared MIME.
- Revoke Blob URLs when no longer needed.

## Limitations

- JavaScript is required.
- Browsers and apps cap URL length; fragments allow far more than query strings, but some chat apps and link shorteners truncate long URLs.
- Input is capped at 200,000 characters, which limits image size (roughly 150 KB decoded).

## Planned Files

| File | Role |
| --- | --- |
| `index.html` | The whole app (markup, CSS, JS) |
| `README.md` | Requirements, deployment, usage, limits |
| `FUNCTIONALITY.md` | Data flow and per-function details |
| `CLAUDE.md` | Project instructions for AI |
| `.github/instructions/` | Testing, dependency, and documentation rules |

## Milestones

1. Write `index.html`: read, normalize, decode, detect, render.
2. Error handling and safe messaging.
3. Local validation with the test matrix in the testing instructions.
4. Write `README.md` and `FUNCTIONALITY.md`.

## Decisions

- Input is capped at 200,000 characters.
- Full size by default; fit to screen when the image is larger than the page; top-right toggle button.
- Dark purple background.
