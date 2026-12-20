# Lesson 08 — curl, wget and HTTP troubleshooting

**Read first:** Linux source documents; [curl documentation](https://curl.se/docs/), [everything curl](https://everything.curl.dev/), [HTTP Semantics RFC 9110](https://www.rfc-editor.org/rfc/rfc9110).

## Concepts to understand
URLs, methods, headers, status codes, redirects, TLS verification, request bodies, content negotiation, cookies, timeouts, proxies, and the distinction between transport errors and HTTP error responses.

## Problems
- **LNX-HTTP-01 (5 min):** Fetch a URL while displaying response headers and status code separately. **Pass:** report status, content type and redirect behavior.
- **LNX-HTTP-02 (7 min):** Send GET, HEAD and POST requests to a local test endpoint. **Pass:** explain method semantics and show the request body.
- **LNX-HTTP-03 (8 min):** Add custom headers, URL-encoded parameters and JSON body. **Pass:** server receives exactly the intended values.
- **LNX-HTTP-04 (8 min):** Follow redirects, limit redirect count, set connection and total timeouts. **Pass:** demonstrate each behavior against controlled endpoints.
- **LNX-HTTP-05 (10 min):** Diagnose a failed HTTPS request without disabling certificate verification. **Pass:** identify certificate, DNS, connection, or HTTP-layer cause.
- **LNX-HTTP-06 (10 min):** Download a file with resume support and verify its checksum. **Pass:** checksum matches and partial-download behavior is understood.
- **LNX-HTTP-07 (10 min):** Call a local JSON API with curl, parse the response, and handle non-2xx status codes. **Pass:** script exits nonzero on HTTP failure.

## Cold-pass checklist
For each problem: L: ___ | C1: ___ | C2: ___ | C3: ___ | C4: ___ | C5: ___
