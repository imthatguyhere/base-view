# Base View — Functionality

Everything lives in `index.html`: markup, a `<style>` block, and one inline `<script>`.

## Data Flow

```text
URL ─► getPayload ─► length check ─► normalizeBase64 ─► decodeBase64 ─► detectMime ─► render ─► applyMode
                          │                │                 │              │            │
                          └────────────────┴─────────────────┴──────────────┴────────────┴─► showError (textContent)
```

1. `main()` calls `getPayload()` for the raw string.
2. A payload longer than `MAX_INPUT_CHARS` is rejected.
3. `normalizeBase64()` produces canonical padded base64, then `decodeBase64()` produces a `Uint8Array`.
4. `detectMime()` identifies the image type from the bytes; `null` means "not an image".
5. `render()` wraps the bytes in a `Blob` with that MIME type and sets the `<img>` source.
6. When the image loads, `applyMode()` picks full or fit view and shows or hides the toggle.
7. Any `Error` thrown along the way is shown by `showError()`.

## Configuration

| Constant | Value | Purpose |
| --- | --- | --- |
| `MAX_INPUT_CHARS` | `200000` | Payload length cap (characters), checked before decoding. |
| `QUERY_PARAM` | `"d"` | Query parameter used when there is no fragment. |
| `SVG_SNIFF_BYTES` | `2048` | Leading bytes decoded as text when checking for SVG. |
| `DRAG_THRESHOLD` | `4` | Pixels of pointer movement before a press on the toggle becomes a drag. |

State variables: `blobUrl` (the current Blob URL, revoked on `pagehide`), `userMode` (`"fit"`, `"full"`, or `null` for automatic), `drag` (active toggle drag state), and `suppressClick` (ignore the click after a drag).

## Markup

- `#image`: the `<img>`, hidden until it loads.
- `#error`: a `role="alert"` `<div>` for messages.
- `#toggle`: the top-right `<button>`, hidden until needed.
- A `<noscript>` message for browsers with JavaScript disabled.
- Meta tags: `viewport`, `robots` = `noindex`, and `referrer` = `no-referrer`.

## Styles

- CSS variables on `:root`: `--bg` (`#1a0b2e`), `--fg`, `--accent`, `--accent-hover`, `--border`.
- `body` is a flex container; `#image` uses `margin: auto` so it is centered but never clipped when larger than the page.
- `body.fit #image` limits the image to `100vw` × `100vh` with automatic width and height, which preserves the aspect ratio.
- `body.full #image` removes those limits so the image shows at natural size and the page scrolls.
- `#toggle` is `position: fixed` at the top right, with `cursor: grab` (`grabbing` while the `dragging` class is set), `touch-action: none`, and `user-select: none` so it can be dragged.

## Script

### `getPayload()`

Returns the raw payload. The fragment wins: it is percent-decoded (a literal `+` is left alone) and returned. Otherwise the `d` query parameter is returned, or an empty string.

### `normalizeBase64(raw)`

Converts any accepted spelling to canonical base64:

1. Removes a leading `data:...,` prefix.
2. Turns spaces back into `+` (URL decoding turns `+` into a space) and removes CR, LF, and tabs.
3. Maps `-` to `+` and `_` to `/`, and removes trailing `=`.
4. Throws if the result is empty, contains characters outside the base64 alphabet, or has a length of 1 mod 4.
5. Re-adds `=` padding.

### `decodeBase64(b64)`

Runs `atob` and copies the result into a `Uint8Array`. Throws a plain "not valid base64" error if `atob` fails.

### `hasAscii(bytes, offset, text)`

Helper that returns true when the bytes at `offset` equal the ASCII `text`.

### `detectMime(bytes)`

Detects the type from content only, and ignores any MIME in a `data:` prefix. The checks are:

| Format | Check |
| --- | --- |
| PNG | `89 50 4E 47 0D 0A 1A 0A` |
| JPEG | `FF D8 FF` |
| GIF | `GIF87a` or `GIF89a` |
| WebP | `RIFF` at 0 and `WEBP` at 8 |
| BMP | `BM` |
| ICO | `00 00 01 00` |
| AVIF | `ftyp` at 4 and brand `avif` or `avis` at 8 |
| SVG | After optional whitespace the text starts with `<` and contains an `<svg` element within the first `SVG_SNIFF_BYTES` bytes |

Returns `null` when nothing matches, which includes HTML and plain text.

### `showError(message)`

Hides the image and toggle and shows the message using `textContent` only.

### `imageExceedsViewport()`

True when the image's natural width or height is larger than `document.documentElement.clientWidth` or `clientHeight`.

### `applyMode()`

Decides the view:

- Image does not exceed the viewport: full size, toggle hidden.
- Image exceeds the viewport: the user's choice (`userMode`) if set, otherwise fit. The toggle is visible, and its label shows the mode you would switch to ("Full size" or "Fit to screen").

It sets the `fit` or `full` class on `body`. Because the check is repeated on resize, the toggle disappears if the window grows large enough, and returns if it shrinks again.

### `render(bytes, mime)`

Creates a `Blob` URL and assigns it to `#image`. The `onload` handler clears any error, shows the image, and calls `applyMode()`. The `onerror` handler calls `showError()`.

### `main()`

Runs the data flow above and wraps it in `try`/`catch`, so every failure ends in `showError(e.message)`. The messages are fixed strings and the limit message includes only the numeric constant, so no URL input is echoed.

### `placeToggle(left, top)` and `clampToggle()`

`placeToggle` sets the button's `left`/`top` (and clears `right`) after clamping so it stays fully inside `document.documentElement.clientWidth` × `clientHeight`. `clampToggle` re-applies the stored position after `applyMode()` (the label width can change) and on resize; it does nothing if the button is hidden or was never dragged.

### Dragging the toggle

- `pointerdown` (primary button): records the grab offset and start point in `drag`, and captures the pointer.
- `pointermove`: once the pointer has moved at least `DRAG_THRESHOLD` (4 px), the press becomes a drag, the `dragging` class is added, and the button follows the pointer via `placeToggle`.
- `endDrag` (`pointerup`/`pointercancel`): clears `drag`. If the pointer had moved, `suppressClick` is set (and reset on the next tick) so the click fired on release does not toggle the view.
- Pointer events cover mouse, touch, and pen; CSS `touch-action: none` stops the page from scrolling during a touch drag. Keyboard activation (Enter/Space) is unaffected.
- The position lives only in memory and resets on reload.

### Event wiring

- `#toggle` click: ignored if `suppressClick` is set; otherwise flips `userMode` and calls `applyMode()`.
- `resize`: calls `applyMode()` once an image has loaded.
- `hashchange`: reloads the page so a new fragment is processed.
- `pagehide`: revokes the Blob URL.
