# Changelog

## 0.2.0 - 2026-12-30

- Pin validated public DNS destinations for HTTP hops and TLS probes, validate redirects, and require TLS 1.2 or newer.
- Restore patched MCP 1.x compatibility and align the runtime version.
- Breaking: relevant configured proxies now cause pinned HTTP requests to fail closed; see the migration guide.
- Pin MCP readiness HTTP POST and GET destinations, reject redirects and credentials, and cap each response at 200,000 bytes.

## Unreleased

## 0.1.10 - 2026-08-29

Skill layer ships in-package (`skill/SKILL.md`). CLI `call` already existed; this release documents the MCP-or-skill surface.

## 0.1.9 - 2026-08-28

- Array `maxItems` overflows return `input_limit_exceeded` (not generic `invalid_input`) so oversized DNS diffs fail closed before parsing.
- Reject out-of-range UUID batch sizes instead of silently clamping them.
- Add six local-first preflights derived from aggregate external Commerce sales:
  reproducible sampling, Base gas budget, DNS/header diffs, x402 payment policy,
  and image delivery contract validation.
- Correct stale public tool counts and make the BLS smoke test deterministic.

## 0.1.3 - 2026-07-30

- Add a deterministic loyalty reward quote with ledger-ready output.
- Internal refactor: split the ~1k-LOC `_internal/_tools_web` monolith into per-domain modules under `_internal/web/` (`extract`, `network`, `x402`, plus shared `_common` helpers). The composite report tools stay in `_tools_web`, which now re-exports every leaf so all existing imports and patch targets are unchanged. No public API, tool names, or behaviour changed; added per-domain tests.
- Run the independent x402 endpoint checks concurrently, then fetch discovered resource and tool counts concurrently. This preserves the response contract while bounding the probe by network phases instead of the sum of seven request timeouts.

## 0.1.2 - 2026-05-22
- Add `url_canonicalize(url)` pure helper that lowercases scheme/host, drops default ports, strips `utm_*`, `gclid`, `fbclid`, `mc_eid`, `ref`, `ref_src` and related tracking params, sorts the surviving query, and optionally preserves a meaningful fragment. Useful for cache keys and dedup.
- Exposes `url_canonicalize` from package root.

## 0.1.1
- Contact/support email surfaced across docs and manifest.
