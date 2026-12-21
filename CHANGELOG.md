# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/). Release notes on GitHub are generated from this file.

## [Unreleased]

### Changed
- Build image `golang:1.27-alpine` re-pinned from `sha256:116c17d8...` to `sha256:8a75a689...`
  (build stage only: Alpine 3.25.0 -> 3.25.1, apk-tools/libapk 3.0.11 -> 3.0.12). Go stays 1.27.5
  (identical `go` binary). The runtime image (`FROM scratch`) is unchanged: the CA bundle is
  byte-identical and the release binary is reproduced bit-for-bit. No code changes, no configuration changes.

## [0.1.1] - 2026-12-15

Dependency update of the container image and binaries. No code changes, no configuration changes, no breaking changes.

### Security
- **Go 1.27.4 -> 1.27.5** (build image `golang:1.27-alpine` re-pinned from `sha256:70bd7dde...` to `sha256:116c17d8...`). `go.mod` toolchain line `go1.27.5`.
  The binary is statically linked, so this updates the Go runtime and standard library inside the image and the release binaries.
  `govulncheck` reported these standard library vulnerabilities on a reachable code path with Go 1.27.4; all are fixed in 1.27.5:
  - [GO-2026-7038](https://pkg.go.dev/vuln/GO-2026-7038): excessive memory consumption from unused JSON errors in decoding (`encoding/json`).
  - [GO-2026-7049](https://pkg.go.dev/vuln/GO-2026-7049): HTTPS proxy HTTP/2 connection pooled under target authority (`net/http`).
  - [GO-2026-7051](https://pkg.go.dev/vuln/GO-2026-7051): excessive CPU consumption in IDNA processing (`net/http`).
  - [GO-2026-7052](https://pkg.go.dev/vuln/GO-2026-7052): excessive CPU usage in ReverseProxy when forwarding many trailers (`net/http/httputil`; flagged via the shared HTTP/2 code in `net/http`).
  Not reachable, fixed anyway: [GO-2026-7037](https://pkg.go.dev/vuln/GO-2026-7037) (media type parsing), [GO-2026-7039](https://pkg.go.dev/vuln/GO-2026-7039) (`mime/multipart`).
  With Go 1.27.5, `govulncheck` reports no vulnerabilities.

### Changed
- **MCP Go SDK v1.8.0 -> v1.9.1** (behaviour visible to clients, no configuration change):
  - standard JSON-RPC error codes: `-32603` for internal errors (was `0`), `-32600` for requests before `initialize`;
  - exact JSON number handling during schema validation (no `float64` rounding of large integers);
  - idle Streamable HTTP response streams send a keep-alive comment every 30 s, so reverse proxies no longer drop slow calls;
  - hardened stdio transport (message size limit holds across read boundaries).
  - v1.9.1 fixes a regression of v1.9.0: integer tool arguments written as `3.0` or `1e2` failed to unmarshal (e.g. `limit: 5.0` from some clients).
- **github.com/google/jsonschema-go v0.4.3 -> v0.4.4**: fails on schema reference cycles instead of overflowing the stack, classifies `json.Number` values correctly.
- `golang.org/x/sys` v0.50.0 -> v0.51.0 (indirect).

### Verification
- unit (`-race`, incl. the Streamable/SSE token tests), vet, staticcheck, govulncheck, container smoke test, live read-only smoke against the sevDesk trial account (same result as 0.1.0).

## [0.1.0] - 2026-11-24

### Added
- First version of the sevDesk MCP server: stdio, Streamable HTTP (`/mcp`) and legacy SSE (`/sse`).
- Read tools for contacts, invoices, credit notes, orders/offers, parts, vouchers, booking accounts,
  bank accounts and transactions; PDF download of invoices, credit notes and orders.
- Write tier (drafts): contacts, addresses, communication ways, invoices, credit notes, orders, parts,
  vouchers incl. bounded file upload, bank transactions.
- Booking tier: payments, enshrine / mark sent / reset / cancel, e-mail dispatch, delete.
- `sevdesk_call` + `sevdesk_list_operations`: every endpoint of sevDesk's official OpenAPI spec (154 operations)
  with per-operation safety classes.
- Dry-run mode, client-side rate limit, 429 backoff, no automatic retry of ambiguous writes.
- Optional multi-tenant mode: clients bring their own sevDesk token (`X-Sevdesk-Token`), sessions bound to both tokens.

### Notes
- Verified end to end against a sevDesk trial account: all read tools, drafts of contacts, addresses,
  communication ways, invoices, orders, credit notes, parts and vouchers (incl. upload), bank transactions,
  booking (mark sent, payment, reset) and multi-tenant HTTP mode. Quirks found on the way are documented in the README.

### Security
- Read-only by default; write and booking tiers are separate opt-in switches and fail closed.
- Redirects are never followed, base URL must be https, path validation against the operation index.
- Fixed before the first release after a full security audit (all with regression tests):
  - `sevdesk_call` `getPdf`: only exactly `preventSendBy=true` counts as read. sevDesk marked drafts as sent
    **and enshrined them** for values like `" true"` or `2`, which were accepted in read-only mode (verified live).
  - `sevdesk_call` export `enshrine`/`enshrineDocuments` flags: arrays and values like `yes`/`on`/`2` no longer
    pass the write tier; every value that is not clearly false needs the booking tier. Flags are judged on the
    exact serialised value that is sent upstream.
  - Multi-tenant mode: legacy SSE silently used the server's sevDesk token instead of the client's
    `X-Sevdesk-Token` (the SDK does not pass request auth to tool calls over SSE). SSE is now disabled whenever
    `SEVDESK_ALLOW_CLIENT_TOKEN=true`.
  - `SEVDESK_DRY_RUN` now also previews GET operations with side effects (`getPdf` without `preventSendBy`,
    send-by-printing, enshrining exports) instead of sending them.
  - HTTP 5xx answers to writes are reported as ambiguous (may have been applied, look it up before retrying).
  - **Behaviour change:** `MCP_ALLOW_NO_AUTH=true` requires `MCP_HTTP_ADDR` on loopback; the Host-header check
    alone does not stop network peers.
- Hardening: `send_document_email` validates `cc`/`bcc` (max. 10 plain addresses); contact `extra` cannot set
  `id`/`objectName`/`mapAll`; `extra` never adds case variants of keys the tool already set; per-token rate
  limiters are evicted least-recently-used instead of being reset wholesale; the upload path is checked for a
  regular file before it is opened; `MaxHeaderBytes` 64 KiB; `.gitignore` covers `secrets/`.

[Unreleased]: https://github.com/virtualben89/sevdesk-mcp-go/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/virtualben89/sevdesk-mcp-go/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/virtualben89/sevdesk-mcp-go/releases/tag/v0.1.0
