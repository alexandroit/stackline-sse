# Changelog

## 1.0.6 - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 7).

## 1.0.5 - 2026-11-04

- Update development dependency constraints and CI runtimes for reviewed security advisories.
- Preserve the public runtime API; validate the packed package with the existing consumer tests.


## [1.0.2] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


All notable changes are documented in this file.

## [1.0.1] - 2026-08-21

### Added

- Executable local stream, parser, OpenAI Responses, Anthropic Messages, and
  edge-handler examples.
- Integration recipes for provider streams, browsers, Node.js, Workers, and
  low-change package aliases.
- Reproducible parser, encoder, and adversarial-fragmentation methodology.
- First-party documentation analytics that never records stream contents.
- Trusted-publishing workflow for provenance-enabled future releases.

### Changed

- Package tarballs now include the public guides and examples.

No runtime API or declaration behavior changed in this release.

## [1.0.0] - 2026-08-16

### Added

- WHATWG-compatible incremental SSE parser for strings and UTF-8 bytes.
- Pull-based decoding for Response, Web Stream, async iterable, and iterable sources.
- JSON event decoding with optional completion sentinel support.
- Injection-resistant text and JSON encoders.
- Fetch client with resume IDs, retry policy, jitter, Retry-After, and timeouts.
- Callback compatibility for `eventsource-parser` and `@microsoft/fetch-event-source` migrations.
- Backpressure-aware server channel and async-iterable Response helper.
- Default line, event, and callback queue limits.
- ESM, CommonJS, browser, and TypeScript declarations.
- Cross-runtime CI, security tests, deterministic fuzzing, and release artifacts.
- Abort-safe custom Fetch, body factories, and async iterators, including late-response cleanup.
- Request header preservation when adding SSE negotiation and resume headers.

[1.0.0]: https://github.com/alexandroit/stackline-sse/releases/tag/v1.0.0
[1.0.1]: https://github.com/alexandroit/stackline-sse/compare/v1.0.0...v1.0.1
