---
description: always
applyTo: "*"
---

# Dependency Version Instructions

Base View is a single static HTML file: use zero dependencies (plain HTML, CSS and JavaScript, no npm packages, no build tools, no CDN assets). Only add a dependency if it is unavoidable.

When one is added, use the latest stable version available from the official source, and keep it working in current evergreen browsers and on a plain static host.

Do not add outdated, deprecated, prerelease, beta, release-candidate, nightly, or unmaintained versions unless the user explicitly requests it or the project requires it for compatibility.

If the latest stable version cannot be used, document the reason in the final response or change notes, including the version chosen and the compatibility constraint.
