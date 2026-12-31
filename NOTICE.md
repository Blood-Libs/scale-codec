# NOTICE

`scale_codec` (`Blood-Libs/scale-codec`) is an independent, clean-room pure Blood
implementation of the **Polkadot / Substrate SCALE v3** (Simple Concatenating Aggregated
Little Endians) binary serialization protocol, providing zero-allocation `@derive(Copy)`
compact integer codecs (`U128` / `I128`), `ScaleReader`, `SliceScaleWriter`, growable
`ScaleWriter`, and a runtime-metadata-oriented dynamic `ScaleType` / `ScaleValue` codec.

## Upstream Reference Studied

- **Project:** `paritytech/parity-scale-codec` (crate `parity-scale-codec` `3.8.0`)
  - **Repository:** <https://github.com/paritytech/parity-scale-codec>
  - **Crates.io `parity-scale-codec 3.8.0` VCS SHA (`.cargo_vcs_info.json`):** `0972cd7582288e38f6070ff4564f2d050f0dd1ad`
  - **Upstream Git `HEAD` inspected:** `317a8327c4df489ff97d6a2a90a360c657478468`
  - **Original Author / Copyright:** Parity Technologies `<admin@parity.io>` and `parity-scale-codec` contributors
  - **Original License:** `Apache-2.0`

## Specifications Implemented

- **Polkadot / Substrate SCALE v3 Wire Specification:**
  - **Compact / General Integers (`compact.blood`):** All 4 modes (`0b00` single-byte `0..=63`,
    `0b01` two-byte LE `64..=16_383`, `0b10` four-byte LE `16_384..=1_073_741_823`, and `0b11`
    big-integer `(b0 >> 2) + 4` LE value bytes for `>= 2^30`), with unconditional rejection of
    non-minimal / non-canonical encodings (including leading-zero MSB bytes in big-int mode) and
    target-width overflow checks across `u8`, `u16`, `u32`, `u64`, and 128-bit `U128`.
  - **Fixed-Width Little-Endian Primitives (`reader.blood`, `writer.blood`):** `u8`, `i8`,
    `u16`, `i16`, `u32`, `i32`, `u64`, `i64`, 128-bit `U128` / `I128`, IEEE-754 `f32` / `f64`,
    and strict `bool` (`0x00` / `0x01`).
  - **SCALE Special & Tagged Types:** 1-byte `Option<bool>` (`0x00=None`, `0x01=Some(true)`,
    `0x02=Some(false)` matching `parity_scale_codec::OptionBool`), generic `Option<T>`
    (`0x00=None`, `0x01=Some`), `Result<T, E>` (`0x00=Ok`, `0x01=Err`), 1-byte enum variant
    discriminants (including explicit `#[codec(index = N)]` mappings), fixed byte arrays
    `[u8; N]`, length-prefixed byte/vector sequences (`Compact<u32>` count), and strict UTF-8
    strings validated via SIMD (`std.bytes.is_valid_utf8`).
  - **`DecodeAll` Exact-Consumption & Anti-DoS Bounds:** `ScaleReader.finish()` enforces zero
    trailing bytes, while `ScaleLimits` (`max_bytes_len`, `max_items`, `max_depth`) bounds
    untrusted inputs before any allocation.
  - **Dynamic Runtime Schema Codec (`dynamic.blood`):** `ScaleType`, `ScaleField`,
    `ScaleVariant`, `ScaleValue`, `validate_schema`, zero-allocation `validate_type`,
    `decode_value`, and `encode_value`.

## Upstream Compatibility Notes (`parity-scale-codec 3.8.0`)

- `parity-scale-codec 3.8.0` supports `#![no_std]` + `alloc` with `default-features = false,
  features = ["derive"]` (zero host imports on `wasm32-unknown-unknown`) and exposes the 1-byte
  SCALE `Option<bool>` encoding via the `OptionBool` wrapper type (whereas bare `Option<bool>`
  in Rust uses the generic 2-byte `Option<T>` impl).
- `scale_codec` achieves full wire parity in pure Blood (`caps: []`, `0 unsafe`, `0` external
  dependencies) with `@derive(Copy)` `U128`, `I128`, `ScaleReader`, and `SliceScaleWriter`
  proven to perform **0 heap allocations** under `@budget(max_heap_allocs: 0)` for compact
  coding, full primitive/view/UTF-8 decoding, dynamic `validate_type`, and full Substrate
  extrinsic batch round-trips.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
Apache License, Version 2.0 (see `LICENSE`).
