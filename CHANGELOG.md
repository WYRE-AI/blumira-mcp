## [Unreleased]

### Security

- Bump vite to 8.4.3 (via lockfile refresh) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).

### Changed

- **Docker image now runs on Node.js 26 (`node:26-alpine`).** The declared minimum stays Node.js 18 (`engines.node` `>=18.0.0` in `package.json` and `manifest.json`, and the README badge). Node.js 20 reached end of life on 2026-04-30. This releases the Node 26 base image bump merged in #70.

- `tools/list` now returns every tool (27 domain tools plus `blumira_status`) on
  a fresh session. Previously only the navigation tools were listed until
  `blumira_navigate` was called, and Conduit refuses to list or proxy
  `_navigate`, so the domain tools were unreachable behind the gateway
  (WYREAI-757). Domain tools are routed by name with no navigation state.
- `blumira_status` now reports the tool surface by domain instead of the
  current navigation domain.
- Release images are now signed with cosign keyless signing (Sigstore, GitHub OIDC), by digest. The release workflow pin moves to `WYRE-AI/reusable-workflows@4c8ca03`, and the caller grants `actions: read` where it was missing. See "Verifying the image" in the README.

### Removed

- `blumira_navigate` and `blumira_back`, and the per-session navigation state.

### Tests

- Added invocation tests for every domain handler (`findings`, `agents`,
  `users`, `resolutions`, `msp`). Previously only navigation/state, OAuth,
  and the S2S/statelessness guards were tested — each tool's `handleCall`
  (request-shaping into the Blumira client and response mapping) was never
  actually invoked. Tests mock `getClient()` and assert the outbound call
  shape and returned `CallToolResult` for every tool, plus the unknown-tool
  error branch. 39 -> 78 tests; no source changes.

### Fixed

- **The HTTP transport no longer exits on a malformed request (WYREAI-741).** The request
  target was parsed against the client-supplied `Host` header, and a value that does not parse
  (or a target such as `//`) threw inside the request listener before authentication. The
  target is now parsed against a fixed base, so `Host` is no longer consulted, and a target
  that still cannot be parsed gets a `400` JSON response while the server keeps running.

- Container crashed on startup with `ERR_MODULE_NOT_FOUND: Cannot find package
  '@wyre-technology/node-blumira'`. The dependency was declared as a local
  `file:../node-blumira` path that does not exist inside the Docker build,
  so `npm ci` never installed it. Switched to the published registry version
  `^1.0.1` (`@wyre-technology/node-blumira@1.0.1` now ships its compiled
  `dist/` output; `1.0.0` did not).
- Docker `CMD` now starts the HTTP server (`dist/http.js`) when
  `MCP_TRANSPORT=http`, instead of always running the stdio entrypoint
  (`dist/index.js`). The stdio entrypoint never opens a listening socket,
  so the container exited immediately in gateway/ACA deployments and the
  liveness probe could never succeed.
- `/health` (and new `/healthz`) liveness endpoints now always return `200`
  while the process is up. Previously `/health` returned `503` when no
  env-based credentials were present, which wrongly failed the Azure
  Container Apps liveness probe in gateway mode (credentials arrive
  per-request via headers).

## [1.1.1](https://github.com/WYRE-AI/blumira-mcp/compare/v1.1.0...v1.1.1) (2026-04-07)


### Bug Fixes

* **ci:** deploy :latest tag, force revision via env var bump ([8999490](https://github.com/WYRE-AI/blumira-mcp/commit/8999490503309f593d346fef8906554ece850e82))

# [1.1.0](https://github.com/WYRE-AI/blumira-mcp/compare/v1.0.2...v1.1.0) (2026-04-06)


### Features

* support OAuth2 client credentials in gateway mode ([52c572f](https://github.com/WYRE-AI/blumira-mcp/commit/52c572f80215031986919135b1b6b297c9cd9e22))

## [1.0.2](https://github.com/WYRE-AI/blumira-mcp/compare/v1.0.1...v1.0.2) (2026-02-26)


### Bug Fixes

* handle npm ls non-zero exit in pack-mcpb ([a12e850](https://github.com/WYRE-AI/blumira-mcp/commit/a12e8506a3d616e3166ae737243d746e8516e07b))

## [1.0.1](https://github.com/WYRE-AI/blumira-mcp/compare/v1.0.0...v1.0.1) (2026-02-26)


### Bug Fixes

* rename pack-mcpb.js to .cjs for ESM compat ([3cab34e](https://github.com/WYRE-AI/blumira-mcp/commit/3cab34e0f3638bf0054042620f3bdcf177d8830a))

# 1.0.0 (2026-02-26)


### Features

* initial Blumira MCP server ([4ddb67a](https://github.com/WYRE-AI/blumira-mcp/commit/4ddb67ab53e119d4ca6b9b753f3c3e5dc0a9971c))
