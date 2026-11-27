# Cookie Scanner

**A web application and CLI for scanning websites' cookies and classifying them for GDPR compliance.**

[![Platform](https://img.shields.io/badge/platform-Node.js%20%7C%20React%20%7C%20Rust-blue)](#tech-stack)
[![Scanner](https://img.shields.io/badge/scanner-Playwright-2EAD33)](https://playwright.dev/)
[![Docker](https://img.shields.io/badge/docker-ready-2496ED)](Dockerfile)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

[![Buy me a coffee](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/ialias)

🇮🇹 [Leggi in italiano](README.it.md)

Cookie Scanner crawls a website with a real, headless browser, collects every cookie it sets —
first-party and third-party — and classifies each one against a library of known trackers
(Google Analytics, Meta/Facebook Pixel, Microsoft Clarity, Hotjar, Matomo and more), so you can
build a GDPR-compliant cookie inventory without opening dev tools by hand.

The repository contains two independent scanners built at different times:

- **The web application** (Node.js + Express + React), the actively developed tool with a UI,
  auto-classification, inline editing and JSON export — see [Quick start](#quick-start).
- **A standalone Rust CLI** (`rs-cookie-scanner`), a lightweight command-line scanner that reads
  `Set-Cookie` headers from a plain HTTP request — see [Rust CLI](#rust-cli-rs-cookie-scanner).

---

## Contents

- [Features](#features)
- [Quick start](#quick-start)
- [Usage](#usage)
- [API endpoints](#api-endpoints)
- [Export format](#export-format)
- [Cookie categories](#cookie-categories)
- [Rust CLI (`rs-cookie-scanner`)](#rust-cli-rs-cookie-scanner)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Docker](#docker)
- [License](#license)

---

## Features

- **Browser-based scanning** — drives Playwright (Chromium) to navigate a page like a real
  visitor, so cookies set by JavaScript (analytics, ad pixels, consent scripts) are captured, not
  just the ones in the initial HTTP response
- **Multi-page scans** — one primary URL plus up to 10 additional URLs per scan
- **Cookie deduplication** — cookies are deduplicated by name + domain across all scanned pages
- **First/third-party detection** — each cookie is automatically flagged as first-party or
  third-party relative to the scanned domain
- **Auto-classification** — known trackers are matched by name pattern and pre-filled with
  category, provider and a plain-language description
- **Manual editing** — category, provider and description can be edited inline for any cookie
  before exporting
- **JSON export** — download the full, edited cookie catalog as a single JSON file
- **Responsive UI** — usable on desktop, tablet and mobile

## Quick start

### Prerequisites

- Node.js 18+
- npm

### Installation

```bash
# Install server dependencies
npm install

# Install the Playwright browser binary
npx playwright install chromium

# Install client dependencies
cd client && npm install && cd ..
```

### Development

```bash
# Runs server and client together
npm run dev
```

- Server: `http://localhost:3001`
- Client: `http://localhost:5173` (proxies API calls to the server)

### Production

```bash
# Build the client
npm run build

# Start the server (also serves the built client)
npm start
```

## Usage

1. Open the application in your browser
2. Enter a domain or URL (e.g. `https://example.com`)
3. Optionally add extra URLs to scan, one per line, up to 10
4. Adjust the wait time if a site needs more time to fire tracking scripts (default: 3000 ms)
5. Click **Start Scan**
6. Review the results table listing every detected cookie
7. Edit category, provider and description inline where needed
8. Click **Export JSON** to download the finished cookie catalog

## API endpoints

### `POST /api/scan`

Starts a cookie scan.

**Request body**

```json
{
  "url": "https://example.com",
  "additionalUrls": "https://example.com/about\nhttps://example.com/contact",
  "waitTime": 3000
}
```

**Response**

```json
{
  "id": "scan-id",
  "domain": "example.com",
  "scanDate": "2024-01-01T00:00:00.000Z",
  "cookies": [...]
}
```

### `GET /api/scan/:id`

Retrieves a previously run scan result by its ID.

### `PUT /api/scan/:id/cookie`

Updates a cookie's metadata (category, provider, description).

**Request body**

```json
{
  "name": "_ga",
  "domain": ".example.com",
  "category": "analytics",
  "provider": "Google",
  "description": "Used to distinguish users"
}
```

The server also applies `helmet` for security headers, `cors` and `express-rate-limit` to guard
the API against abuse.

## Export format

```json
{
  "domain": "example.com",
  "scanDate": "2024-01-01T00:00:00.000Z",
  "cookies": [
    {
      "name": "_ga",
      "domain": ".example.com",
      "category": "analytics",
      "provider": "Google",
      "description": "Used to distinguish users",
      "httpOnly": false,
      "secure": true,
      "sameSite": "Lax",
      "expires": 1780000000
    }
  ]
}
```

## Cookie categories

| Category | Description |
|---|---|
| `necessary` | Essential for the website to function |
| `analytics` | Used for website analytics and statistics |
| `marketing` | Used for advertising and tracking |
| `preferences` | Stores user preferences |
| `unknown` | Not yet classified |

## Rust CLI (`rs-cookie-scanner`)

Alongside the web app, the repository root is also a Rust crate (`rs-cookie-scanner`) that
performs a much lighter scan: it sends a single HTTP `GET` request (via `reqwest`, following up
to 10 redirects) and parses every `Set-Cookie` header from the response — no JavaScript
execution, no headless browser. It is useful for a quick, dependency-free check from the command
line or in a CI pipeline.

```bash
cargo run -- https://example.com

# Scan multiple URLs and print JSON
cargo run -- https://example.com https://example.org --json

# Or, after building a release binary
cargo build --release
./target/release/rs-cookie-scanner https://example.com --json
```

Each cookie is reported with its name, value, domain, path, `Secure`/`HttpOnly` flags, `SameSite`
policy and expiry, plus a best-effort category (`Necessary`, `Functional`, `Analytics`,
`Marketing`, `Unknown`). Because it only inspects `Set-Cookie` response headers, it will not see
cookies set later by client-side JavaScript — for that, use the Playwright-based web application
above.

**Requirements:** Rust (2024 edition) and Cargo.

## Tech stack

| Layer | Technology |
|---|---|
| Backend (web app) | Node.js, Express |
| Scanner (web app) | Playwright (Chromium) |
| Frontend | React, Vite |
| Styling | Vanilla CSS |
| CLI scanner | Rust, Tokio, reqwest, clap, serde |
| Containerization | Docker |

## Testing

```bash
npm test
```

Runs the Jest suite (`tests/api.test.js`, `tests/classifier.test.js`) covering the scan API and
the cookie classification rules, using Node's experimental VM modules for ESM support.

## Docker

```bash
docker build -t cookie-scanner .
docker run -p 3001:3001 cookie-scanner
```

The image is based on Microsoft's official Playwright image (with Chromium preinstalled),
builds the React client, and serves everything from the Express server on port 3001.

## License

[MIT](LICENSE) © 2026 iAlias
