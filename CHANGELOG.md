<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Changelog

All notable changes to **QRC** are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
While the crate is pre-1.0, minor breaking changes may land in patch releases.

## [Unreleased]

### Changed

- **The shared `docs.yml` is pinned to pipelines v0.0.8**
  (`bc5f32f`) by full commit SHA instead of `@main`, so a change to the
  pipelines default branch no longer reaches this repository's docs
  build unreviewed. v0.0.8 also writes a Content-Security-Policy for
  every Cloudflare-hosted docs site.

## [0.0.8] - 2026-12-06

### Changed

- **`qrcode` 0.14.1 to 0.15.0.** `qrc` re-exports `qrcode::types::QrError`
  as `qrc::QrError`, so that type now comes from `qrcode` 0.15. In 0.15
  `QrError` implements `std::error::Error` only with the `std` feature,
  which `qrc` now turns on; without it `?` into
  `Box<dyn std::error::Error>` stopped compiling.
- **The API docs move to docs.qrclib.com**, on Cloudflare Workers
  instead of GitHub Pages, through the shared `docs.yml` with `host:
  cloudflare`. `/` and `/qrc` answer with a 301 to `/qrc/index.html`,
  every page gets security headers, a missing page gets a 404 status,
  and doc.qrclib.com answers with a 301 to the same path on
  docs.qrclib.com.
- **Workflow permissions.** CI and Release default to `contents:
  read`; only the jobs that write ask for more.

## [0.0.7] - 2026-11-01

### Changed

- **Breaking: the MSRV is now Rust 1.89.0** (was 1.75.0), one floor
  shared with the maintainer's other Rust crates.
- **The MSRV CI job builds on the MSRV.** `rust-toolchain.toml` pins
  `stable`, and rustup prefers that file over the toolchain the job
  installs, so the job had been building on stable. It now sets
  `RUSTUP_TOOLCHAIN` and asserts `rustc --version` first.

## [0.0.6] - 2026-06-25

### Added

- **Structured payload builders** (`payload` module): `vcard::BusinessCard`
  (RFC 6350), `wifi::WifiNetwork`, `mecard::MeCard`, and
  `emvco::MerchantPayment` (EMVCo MPM + CRC-16/CCITT) — dependency-free string
  builders for codes that scanners act on.
- **Offline "art QR" primitives**: `QRCode::to_control_image` (a clean,
  high-contrast control image for a Stable Diffusion QR ControlNet) and
  `QRCode::blend_image` (weaves a background image through the data modules
  while staying scannable), tuned via `BlendOptions`.
- **Module shapes**: `ModuleShape::{Square, RoundedSquare, Circle, Diamond}`
  via `QRCode::with_shape`, for raster and SVG output.
- **Error-correction selection**: `QRCode::with_ec_level` (`EcLevel::{L,M,Q,H}`).
- **WASM bindings** (`wasm` feature): `WasmQRCode` for use from JavaScript.
- Branded business-card example (vCard + centred logo) and a set of focused,
  per-element examples.
- Supply-chain CI: `cargo audit` + `cargo deny`, plus pre-commit hooks for
  secret and large-file scanning.

### Changed

- **BREAKING:** `QRCode::to_png_bytes`, `to_jpg`, `to_jpg_with_quality`, and
  `to_gif` now return `Result<Vec<u8>, image::ImageError>` instead of panicking
  via `.expect(...)`. The `qr_code_to!` macro therefore also yields a `Result`.
  Migration: append `?` or `.unwrap()` at the call site.
- Trimmed the `image` dependency to the required codecs
  (`png`, `jpeg`, `gif`, `ico`), substantially shrinking the dependency tree
  for downstream consumers.
- Minimum Supported Rust Version is now **1.75.0**.

### Fixed

- `QRCode::overlay_image` now renders the code at a usable scale with the
  mandatory 4-module quiet zone and **centres** the overlay, instead of
  rendering at 1px/module and pasting the logo over the top-left finder pattern
  ([#41]). The result is scannable.

### Quality

- 100% test coverage (lines, functions, and regions) and 100% public-item
  documentation; the README was rewritten and verified against the API.

## [0.0.5] - 2024

- Prior releases generated PNG/JPG/GIF/SVG QR codes with colour customisation,
  watermarks, logo overlays, batch generation, and convenience macros.

[0.0.8]: https://github.com/sebastienrousseau/qrc/compare/v0.0.7...v0.0.8
[0.0.7]: https://github.com/sebastienrousseau/qrc/compare/v0.0.6...v0.0.7
[0.0.6]: https://github.com/sebastienrousseau/qrc/compare/v0.0.5...v0.0.6
[0.0.5]: https://github.com/sebastienrousseau/qrc/releases/tag/v0.0.5
[#41]: https://github.com/sebastienrousseau/qrc/issues/41
