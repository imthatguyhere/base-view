---
description: always
applyTo: "*"
---

# Documentation Maintenance Instructions

Provide project context and coding guidelines that AI should follow when generating code, answering questions, or reviewing changes.

Keep `README.md` and `FUNCTIONALITY.md` synchronized with source changes.

Update `README.md` when a change affects user-facing behavior, URL formats (fragment and query string), supported image formats, limits, browser or hosting requirements, error messages, security behavior, or deployment steps.

Update `FUNCTIONALITY.md` when a change affects `index.html` behavior, functions, constants, data flow, base64 normalization or format detection algorithms, validation rules, or limits.

Required `README.md` structure:

- Project title and overview
- Requirements (browser support, JavaScript, hosting notes)
- Deployment (copy `index.html` to any static host)
- Configuration (constants in `index.html`, if any)
- Usage (URL formats, accepted base64 variants, examples)
- Output (what is rendered, error messages)
- Limitations (URL length limits, JavaScript required, SVG handling)
- Architecture and high-level data flow

Required `FUNCTIONALITY.md` structure:

- Data Flow (URL → read hash/query → normalize base64 → decode → detect type → render or show error)
- Configuration (constants and limits)
- One H2 section per function or logical unit in `index.html` (markup, styles, script): purpose, parameters/return values, constants, and key algorithms (base64 normalization, magic-byte detection, Blob/data URI creation, safe error display)

When editing `index.html`, include documentation updates in the same change. If no documentation update is needed, note why in the final response or change notes.
