---
id: testing-e2e-routed-page-framing-a-localhost-server
domain: testing
category: e2e
applies_to: [general, playwright, chromium]
confidence: verified
sources:
  - https://issues.chromium.org/issues/441736393
  - https://github.com/usetrawler/trawler/pull/221
  - https://github.com/openfga/openfga/issues/3318
  - "Field case 2026-12 (a web canvas editor, task m2-verify; recorded by the originating session): requestfailed printed net::ERR_BLOCKED_BY_LOCAL_NETWORK_ACCESS_CHECKS for the iframe; a node:http server on localhost fixed it"
last_verified: 2026-12-07
related: [testing-e2e-e2e-stability, qa-environments-browser-console-capture-gaps]
---

# A Routed Test Page That Frames or Calls a Localhost Server

## When this applies

A Playwright test on Chromium serves its outer page through `page.route()` /
`route.fulfill()` under a made-up origin (`http://x.test`), and that page
iframes or fetches a server on `localhost`/`127.0.0.1`; the iframe stays blank
or the request never arrives.

## Do this

1. Find the real error first: log failed requests.
   ```js
   page.on('requestfailed', r => console.log(r.url(), r.failure()?.errorText));
   ```
2. If it says `net::ERR_BLOCKED_BY_LOCAL_NETWORK_ACCESS_CHECKS`, Chromium's
   Local Network Access check treated the routed page as a public site and
   blocked it from reaching a local address.
3. Serve the outer page from a real loopback server instead — a small
   `node:http` server, or Playwright `webServer` — and `page.goto('http://localhost:PORT/...')`.
   A localhost page reaching localhost is not gated.

| Case | Do |
|------|----|
| The outer page is a test harness (host page around an embed, a preview iframe) | Real loopback server for the host page, as in step 3 |
| The test is about the product being embedded from a public origin | Keep the public-looking origin and give the iframe `allow="local-network-access"`; every iframe in a nested chain needs it |
| The routed page only needs data, no local server | `route.fulfill()` the data too, so nothing leaves the routed origin |

## Edge cases

| Case | Then |
|------|------|
| The same routed page also loads dev-server assets or opens an HMR WebSocket on another local port | Those are blocked too; the loopback-server fix covers them |
| Nothing logs to `requestfailed` | This page does not apply; check CORS, mixed content and TLS next |
| A different browser engine | This check is Chromium's; run the same `requestfailed` diagnosis there before assuming the same cause |

## Instead of

| If you are about to | Do this instead | Why |
|---------------------|-----------------|-----|
| `page.route('http://x.test/**', r => r.fulfill({ body: html }))` for a page that iframes `http://localhost:4499` | Serve that HTML from `http://localhost:PORT` and navigate there | Chromium treats the fulfilled document as public and blocks its local-network requests |

## Sources

- https://issues.chromium.org/issues/441736393 — localhost requests from iframes are blocked by the Local Network Access checks
- https://github.com/usetrawler/trawler/pull/221 — a document served through Playwright `route.fulfill` is treated as public; its loopback/private requests fail with `ERR_BLOCKED_BY_LOCAL_NETWORK_ACCESS_CHECKS` (HMR WebSocket, fetch to another local port)
- https://github.com/openfga/openfga/issues/3318 — an iframe without `allow="local-network-access"` cannot reach the local API in Chrome
- Field case 2026-12 (web canvas editor, Playwright on Chromium; recorded by the originating session): a page routed under `http://x.test` that iframed a localhost server logged `net::ERR_BLOCKED_BY_LOCAL_NETWORK_ACCESS_CHECKS` for the iframe URL; serving the outer page from a `node:http` server on `localhost:4499` fixed it
