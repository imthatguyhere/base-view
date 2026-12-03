# Base View

A single static HTML page that takes a base64-encoded image (any common format) from the URL and displays it on a dark purple page. There is no server code, build step, or dependency.

## Requirements

- A current evergreen browser (Chrome, Edge, Firefox, Safari) with JavaScript enabled.
- Any static host, or none: opening `index.html` directly from disk also works.

## Deployment

Copy `index.html` to any static host (shared hosting, GitHub Pages, an object-storage bucket, etc.). That is the whole deployment.

## Configuration

Constants at the top of the `<script>` in `index.html`:

| Constant | Default | Meaning |
| --- | --- | --- |
| `MAX_INPUT_CHARS` | `200000` | Longest accepted payload, in characters. Longer input is rejected before decoding. |
| `QUERY_PARAM` | `d` | Query string parameter used when there is no URL fragment. |
| `SVG_SNIFF_BYTES` | `2048` | How many leading bytes are inspected when detecting SVG. |
| `DRAG_THRESHOLD` | `4` | Pixels the pointer must move before pressing the toggle button counts as a drag. |

The background color and button styling are CSS variables in the `<style>` block (`--bg`, `--accent`, ...).

## Usage

```text
index.html#<base64>          preferred
index.html?d=<base64>        used when there is no fragment
```

The fragment is preferred because it is never sent to the server, so it avoids server URL length limits and keeps the image data out of server logs.

Accepted input variants:

- Standard and URL-safe base64 (`-` and `_`).
- Missing `=` padding.
- `+` that was turned into a space by URL decoding, and stray whitespace.
- An optional `data:image/...;base64,` prefix. The declared type is ignored; the real type is detected from the bytes.

Supported formats: PNG, JPEG, GIF, WebP, BMP, ICO, AVIF, SVG.

Example (a 1×1 PNG):

```text
index.html#iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAIAAACQd1PeAAAADElEQVR4nGM4kfIfAAQjAixDAuFxAAAAAElFTkSuQmCC
```

## Output

- The image is shown on a dark purple background (`#1a0b2e`).
- **Full size** by default. If the image is larger than the page in either dimension, it starts **fit to screen** (aspect ratio preserved) instead.
- A button in the top right toggles between **Full size** and **Fit to screen**. It is hidden when the image already fits the page. The view is re-evaluated when the window is resized.
- The button can be dragged anywhere on the page (mouse, touch, or pen). A press that moves less than 4 pixels is still a click. It stays inside the visible page, including after a resize. Its position is not remembered between page loads.
- Problems are shown as a short message instead of an image:
  - No data in the URL.
  - Data over the 200,000-character limit.
  - Data that is not valid base64.
  - Data that is not a recognized image.
  - An image the browser cannot display.

## Limitations

- JavaScript must be enabled.
- The 200,000-character cap allows roughly 150 KB of decoded image.
- Browsers, chat apps, and link shorteners impose their own URL length limits. Fragments allow far more than query strings, but some apps still truncate long links.
- Changing the fragment on an open page reloads it.

## Architecture

One file, three parts: markup (an `<img>`, an error `<div>`, and the toggle `<button>`), CSS, and an inline script.

Data flow:

1. Read the payload from `location.hash`, else from the `d` query parameter.
2. Reject it if it is longer than `MAX_INPUT_CHARS`.
3. Normalize it to canonical base64 and decode it to bytes with `atob`.
4. Detect the image type from magic bytes.
5. Create a `Blob` URL with that type and set it as the `<img>` source.
6. Choose full or fit view from the image and viewport sizes.

Safety: the image is only ever rendered through `<img>`, so scripts inside an SVG do not run. Messages are set with `textContent`, so URL input is never interpreted as HTML.

See [FUNCTIONALITY.md](FUNCTIONALITY.md) for per-function details.
