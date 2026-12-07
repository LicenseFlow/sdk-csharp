# Changelog

All notable changes to the LicenseFlow .NET SDK will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.4.0](https://github.com/Lade007/seamless-ux-studio/compare/sdk-cs-vv2.3.0...sdk-cs-vv2.4.0) (2026-12-07)


### Features

* **milestone6:** implement multi-region federation, native desktop parity, otel tracing, and marketplace packaging ([a941ffd](https://github.com/Lade007/seamless-ux-studio/commit/a941ffd7da695f46c59fc6787621a9a957fa38a3))
* **platform:** consolidate duplicate pages, modernize sidebar, enforce tier gating, and align CLI/SDK canonical endpoints ([e2d2d68](https://github.com/Lade007/seamless-ux-studio/commit/e2d2d68404960b9e555cb8af56379cba28ae5bb9))
* **roadmap:** multi-region federation, desktop native parity (C++/C#), docs search & scroll fix, AI governance SEO ([de38318](https://github.com/Lade007/seamless-ux-studio/commit/de3831801389a6df9f270b0c0fe287792fb690b4))

## [2.3.0] - 2026-10-13

### Changed
- Core calls (verify, activate, deactivate, checkout, lease status, offline, usage, entitlements, authorize) use the new canonical API addresses on api.licenseflow.dev, e.g. `/v1/licenses/verify`.
- If the gateway does not recognise a new address it falls back once to the legacy path. Self-hosted and direct backend URLs keep using legacy paths.
- Legacy paths remain supported indefinitely; no code changes are required.

## [2.1.0] - 2026-02-17

## [2.2.0] - 2026-05-17

### Added
- `UpdateEntitlementAsync(id, updates)` for PUT-style entitlement edits (parity with JS/Python/PHP/Ruby)
- `ValidateProofOffline(proof, secret)` HS256 JWT verification (parity with other SDKs)
- `ConsumeCreditsAsync(...)` now accepts optional `metadata` dictionary

### Added
- Environment scoping support: `environmentId` parameter in all license operations
- Cache isolation between environments
- Floating license lease methods: `CheckoutLicenseAsync()`, `CheckinLicenseAsync()`, `GetLeaseStatusAsync()`
- Credit system methods: `ConsumeCreditsAsync()`, `GetCreditsBalanceAsync()`
- Heartbeat support: `StartHeartbeat()`, `StopHeartbeat()`

### Changed
- Cache key format now includes environment context
- Defaults to `"default"` environment when `environmentId` is null

## [2.0.0] - 2026-01-19

### Added
- Entitlements system: `HasFeature()`, `GetEntitlement()`
- Release management: `CheckForUpdatesAsync()`, `DownloadArtifactAsync()`
- Offline licensing: `VerifyOfflineLicense()` with Ed25519 signature verification

### Changed
- Verification response now includes optional `Entitlements` property
- Full async/await support across all methods

## [1.0.0] - 2025-06-01

### Added
- Initial release with license activation, verification, and deactivation
- Hardware ID auto-detection via machine name
- In-memory caching with configurable TTL
- HttpClient-based networking
- Custom exception classes

[2.1.0]: https://github.com/licenseflow/csharp-sdk/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/licenseflow/csharp-sdk/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/licenseflow/csharp-sdk/releases/tag/v1.0.0
