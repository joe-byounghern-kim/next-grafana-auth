# Changelog

## 1.2.0 - 2026-12-12

### Fixed

- Reject non-ASCII identities and all control characters before constructing
  auth-proxy headers, returning 400 instead of leaking invalid identities to
  Grafana or failing with 500 (#107).
- Propagate incoming request cancellation to upstream fetches and buffered
  response-body reads. Client cancellations return 499 instead of 504, while
  the existing response-header timeout still returns 504 (#109).
- Reset iframe loading state when dashboard or loading options change, and detect
  same-origin HTTP/JSON error responses without treating inaccessible cross-origin
  documents as errors. Preserve timeout/error callbacks and loading transitions (#122).

### Maintenance

- Refresh Next.js to 16.4.6 in all four maintained apps and the root tooling
  lockfile to clear critical and high advisories (GHSA-673q-mjm6-r5xr,
  GHSA-2464-fhr4-w9xw, GHSA-p3m5-59mp-jv5r).
- Refresh root tooling within existing ranges to clear high-severity undici and
  Vite advisories: undici 8.12.4, Vite 8.3.8, and Vitest 4.1.12 with its pinned
  V8 coverage provider.
- Refresh the root tooling lockfile's cross-spawn to 7.1.2 within its existing
  dependency range to clear critical Windows command/argument injection
  advisories (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh,
  GHSA-w3gc-668g-rf8f).
- This maintenance refresh leaves runtime source, public exports, consumer peer
  ranges, and Grafana stack configuration unchanged. Applications must patch
  their own Next.js dependencies.
- Prepare 1.2.0 metadata and refresh the four applications' local-package lock
  metadata without changing their application versions.

## 1.1.2 - 2026-10-15

### Integration skill

- Add copyable, session-guarded App Router and client dashboard templates, with
  exact Grafana auth-proxy configuration and aligned default/custom proxy paths.
- Clarify status-code ownership, header-only request timeouts, safety-filtered
  forwarding, path-prefix validation, and Grafana Live WebSocket limitations.
- Add server-side NextAuth v4 and version-aware Clerk mapper sketches, a 1.0.x
  upgrade retest path, better discovery triggers, and installed-version checks.
- Keep the entry skill short and consumer-focused. Supporting files travel with
  the skill installed from GitHub, not in the npm tarball.

### Maintenance

- Add Vitest skill drift guards for YAML frontmatter, self-contained links,
  source exports/properties/defaults, canonical Grafana configuration, guarded
  GET/POST identity mapping, and template typechecking against source and
  available built package declarations.
- Add a development-only YAML parser for frontmatter validation. Refresh
  compatible sharp 0.35.5 and source-map-js 1.2.2 patches across all five lockfiles
  to clear newly reported high-severity dependency audit blockers.
- Prepare 1.1.2 package metadata and refresh all four application lockfiles
  without changing the applications' own versions.
- Runtime source, public exports, consumer peer ranges, and Grafana stack
  configuration are unchanged. Applications must patch their own dependencies.

## 1.1.1 - 2026-10-02

### Documentation and integration skill

- Clarify App Router scope, consumer compatibility versus contributor tooling,
  and the distinction between private Grafana URLs and public proxy root URLs.
- Correct embedding setup, custom proxy path guidance, and authenticated
  verification. Health checks and iframe load events do not prove identity,
  authorization, or panel rendering.
- Update the installable integration skill to preserve existing session systems,
  await route parameters, verify signed-out rejection, and sanitize diagnostics.
- Remove references to nonexistent generated docs and duplicated example version
  inventories. Document iframe, timeout, and Grafana Live WebSocket limitations.
- Warn before destructive demo volume resets and document the current PR,
  signed-tag, npm preflight, and release-recovery workflow.

### Release maintenance

- Refresh compatible dependency patches to clear high/critical audit blockers:
  Next.js 16.3.8 in all four maintained apps and the root tooling lockfile,
  brace-expansion 5.0.12, and undici 8.11.2 in root tooling.
- Keep runtime source, public exports, consumer peer ranges, and Grafana stack
  configuration unchanged. Consumer apps must patch their own dependencies.
- The previously documented low-severity esbuild development-server advisory
  remains an upstream tooling limitation. No override or audit suppression is used.

## 1.1.0 - 2026-09-20

Changes since the last npm release, 1.0.2. Version 1.0.3 was not published.

### Proxy and dashboard fixes

- Return upstream redirects to the browser rather than following them with trusted
  identity headers. Preserve the upstream `Location` header.
- Block hop-by-hop request headers, including headers named by `Connection`, even
  when explicitly included in the forwarding allowlist.
- Preserve multiple upstream cookies and handle bodyless responses correctly.
- Normalize trailing slashes in proxy and dashboard URLs.
- Allow `sandbox={null}` to omit the iframe sandbox attribute. The default remains
  `allow-scripts allow-same-origin allow-forms`.

### Compatibility

- Keep the existing package entry points and consumer peer dependency ranges.
  Node.js 18.18 or later is required. Repository development uses newer Node.js
  versions documented in CONTRIBUTING.md.
- Keep Grafana's public root URL aligned with the proxy path so browser redirects
  resolve correctly. Consumer applications must upgrade their own dependencies.

### Documentation

- Shorten the setup guide and integration skill while retaining authentication,
  proxy-path, and Grafana configuration requirements.
- Verify documentation links in pull-request CI.

### Maintenance

- Update example React dependencies to 19.3.0 and refresh compatible lint, test,
  and TypeScript declaration tooling. TypeScript stays on 5.9.3.

- Update the examples to Next.js 16.3.5 and refresh lockfiles to address Next.js,
  sharp, and Vitest advisories. Consumer peer dependency ranges are unchanged.
  Applications must update their own Next.js dependencies separately.
- Group routine example updates across directories and group security fixes
  separately. Keep major version updates out of routine groups.
- Keep dependency PRs out of automatic stale closure. Check routine updates monthly
  with one open version-update PR per entry, while keeping security updates enabled.
- Remove a redundant iframe load callback and comments that repeat the code.
  Public APIs and loading behavior are unchanged.

### Known development dependency issue

- tsup 8.5.1 requires esbuild `^0.27.0`, which remains affected by
  [GHSA-g7r4-m6w7-qqqr](https://github.com/advisories/GHSA-g7r4-m6w7-qqqr).
  The low-severity advisory concerns the development server on Windows. This
  repository uses esbuild for package builds, not that server. No dependency
  override or audit suppression is applied.
