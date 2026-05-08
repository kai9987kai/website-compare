# Resilient Site Comparator v2.2

A modern single-file web app for comparing two websites with resilient fetch handling, automatic fallback reports, similarity scoring, keyword analysis, readability metrics, visual comparisons, diagnostics, exports, and built-in browser tests.

## Overview

**Resilient Site Comparator** is an advanced web difference intelligence dashboard. It compares two site URLs using a live comparison API when available, then gracefully falls back to deterministic local demo data if the browser blocks the request or the backend is unavailable.

This version was specifically hardened against common browser-side failures such as:

- `TypeError: Failed to fetch`
- CORS blocking
- API downtime
- Request timeouts
- Offline mode
- Unsafe `document.write` script parsing issues
- Literal `</script>` parser-breaking strings

The app is built as a **single HTML file** with embedded CSS and JavaScript, making it easy to run, host, modify, and extend.

---

## Features

### Core Comparison

- Compare two website URLs side by side
- Automatic URL normalization
- Content length comparison
- Percentage difference calculation
- Word count and unique word count
- Sentence count
- Estimated read time
- Readability grade approximation
- Longer-site detection
- Similarity score visualization

### Resilient Fetch System

- Attempts live API comparison first
- Uses timeout protection
- Optional retry mode with backoff
- Explains fetch failure reasons
- Falls back to local deterministic demo data
- Prevents fatal `TypeError: Failed to fetch` crashes

### Intelligence Panels

- Keyword extraction
- Shared keyword detection
- Fingerprint similarity scoring
- Compact token-level diff view
- AI-style generated insights
- SEO and accessibility-style audit checks
- Runtime diagnostics panel

### Developer and Debugging Features

- Built-in browser self-tests
- Diagnostics for fetch, clipboard, fallback, retry, and embed safety
- Safe HTML escaping
- Safer script-source handling for `document.write`
- Console test table output
- Local history storage

### Export and Sharing

- Export full report as JSON
- Export summary as CSV
- Copy report to clipboard
- Copy shareable comparison link
- Store recent comparisons locally

### UI Features

- Responsive glassmorphism dashboard
- Dark and light theme toggle
- Tabbed results interface
- Visual comparison bars
- Toast notifications
- Loading and success/error states
- Keyboard shortcuts

---

## Demo

Open the HTML file directly in a browser, or host it with any static web server.

Example URLs to test:

```text
https://example.com
https://example.org
