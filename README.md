# `scale_codec` — Pure Blood Zero-Alloc Polkadot / Substrate SCALE v3 Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/scale-codec/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/scale-codec/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/scale-codec@v0.1.0 --name scale_codec`
> **Docs & Benchmarks:** [blood-libs.github.io/scale-codec/](https://blood-libs.github.io/scale-codec/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.326 ms | 0.516 ms | **Blood 1.59× faster** |
| WASM32 `Oz` gz | 8.4 KiB | 13.1 KiB | -36% |
| Native ELF / RSS | 157.1 KiB / 1880 KiB | 314.4 KiB / 2196 KiB | -50% ELF |
| LLVM Tests | 50/50 passed (0.96s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **Polkadot / Substrate SCALE v3** (*Simple Concatenating Aggregated
Little Endians*) binary wire codec in pure **Blood `v0.0.26`**, interoperable byte-for-byte with
`parity-scale-codec 3.8.0` and Substrate / Polkadot runtimes.

Core capabilities:

- **128-Bit Integers & SCALE `Compact` Codec (`compact.blood`, `@derive(Copy)` zero-alloc):**
  - First-class 16-byte `@derive(Copy, Eq, Show)` `U128 { lo: u64, hi: u64 }` and
    `I128 { lo: u64, hi: u64 }` with `from_u64`, `from_i64` (sign-extending), `from_le_bytes`,
    `to_le_bytes`, `leading_zeros`, and unsigned ordering (`cmp_val`).
  - Full support for all 4 SCALE Compact modes (`0b00` 1B `0..=63`, `0b01` 2B `64..=16_383`,
    `0b10` 4B `16_384..=1_073_741_823`, and `0b11` big-int `(b0 >> 2) + 4` LE bytes up to 17B
    for `U128.max()`).
  - Exact length helpers `compact_len_u{8,16,32,64,128}`, zero-alloc slice encoders
    `encode_compact_u{8,16,32,64,128}_into`, and strict decoders
    `decode_compact_u{8,16,32,64,128}` unconditionally rejecting non-canonical / non-minimal
    encodings (including zero MSB bytes in big-int mode) and target-width overflow.
- **Zero-Copy `ScaleReader` (`reader.blood`, `@derive(Copy)` zero-alloc over `[u8]`):**
  - Strict `read_bool` (`0`/`1`), SCALE 1-byte `read_option_bool` (`0x00=None`,
    `0x01=Some(true)`, `0x02=Some(false)`), `read_option_tag` (`0`/`1`), `read_result_tag`
    (`ResultTag.Ok`/`ResultTag.Err`), `read_enum_tag` (`u8`).
  - All LE fixed-width primitives: `read_u8`, `read_i8`, `read_u16`, `read_i16`, `read_u32`,
    `read_i32`, `read_u64`, `read_i64`, `read_u128`, `read_i128`, `read_f32`, `read_f64`.
  - Compact reads `read_compact_u{8,16,32,64,128}` and `read_vec_len` (enforcing
    `ScaleLimits.max_items`).
  - Zero-copy `read_fixed_bytes`, `read_bytes_32`, anti-DoS bounded `read_bytes_view`, SIMD
    UTF-8 validated `read_str_view` (`std.bytes.is_valid_utf8`), owned `read_bytes_vec` /
    `read_string`, and exact-consumption `finish()` (`DecodeAll::decode_all`).
- **Canonical Wire Writers (`writer.blood`):**
  - Zero-allocation `SliceScaleWriter` writing directly into caller-owned `mut [u8]` buffers
    using hardware LE stores and SIMD bulk copies (`std.slice.copy_bytes`), plus growable
    `ScaleWriter` backed by `std.bytes.Bytes`.
- **Dynamic Runtime Schema Codec (`dynamic.blood`):**
  - `ScaleType`, `ScaleField`, `ScaleVariant` (with explicit Substrate `#[codec(index = N)]`
    variant indices), `ScaleValue`, schema validation (`validate_schema`), zero-allocation wire
    validation (`validate_type`), `decode_value`, and `encode_value`.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external
  dependencies (`std` only) — compiles identically to native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` with **0 host imports**.
- **Proven zero allocations:** Verified with `@budget(max_heap_allocs: 0)` across compact
  encoding/decoding, `ScaleReader`, `SliceScaleWriter`, dynamic `validate_type`, and full
  Substrate extrinsic batch decode + re-encode round-trips.
- **Zero lint findings:** Passes `blood check`, `blood test --engine vm` (`50` tests
  including `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property tests, and zero-trap
  fuzzing), and `blood lint` (`0 lint findings`).

## Installation

Add `scale_codec` to your `package.blood`:

```blood
Package {
    name: "my_substrate_node"
    src: "."
    deps: [
        Dep { name: "scale_codec", git: "https://github.com/Blood-Libs/scale-codec", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Decode + Re-Encode Round-Trip (`0` Heap Allocations)

```blood
let buf: [u8; 256] = [0u8; 256]
let w: scale_codec.SliceScaleWriter = scale_codec.SliceScaleWriter.new()
w.write_compact_u32(mut buf, 23_456_789u32)?
w.write_bytes_32(mut buf, [0xAAu8; 32])?
w.write_compact_u128(mut buf, scale_codec.U128.new(10_000_000_000u64, 0u64))?
w.write_option_bool(mut buf, .Some(false))?
w.write_result_tag(mut buf, .Ok)?
w.write_u64(mut buf, 500_000u64)?
w.write_str(mut buf, "polkadot-1003000")?

let wire: [u8] = buf[0u64..w.written_len()]
let r: scale_codec.ScaleReader = scale_codec.ScaleReader.new(wire)
let block_num: u32 = r.read_compact_u32()?
let parent_hash: [u8; 32] = r.read_bytes_32()?
let balance: scale_codec.U128 = r.read_compact_u128()?
let finalized: Option<bool> = r.read_option_bool()?
let outcome: scale_codec.ResultTag = r.read_result_tag()?
let weight: u64 = r.read_u64()?
let spec_utf8: [u8] = r.read_str_view()?
r.finish()?
```

### Dynamic Schema Validation & Decoding (`RuntimeMetadata`-Style)

```blood
let schema: scale_codec.ScaleType = .Struct {
    fields: [
        scale_codec.ScaleField { name: "block", ty: .CompactU32 },
        scale_codec.ScaleField { name: "finalized", ty: .OptionBool },
        scale_codec.ScaleField { name: "spec", ty: .Str },
    ],
}
scale_codec.validate_schema(schema, 32u32)?
let val: scale_codec.ScaleValue = .Struct([
    .U32(16_384u32),
    .OptionBool(.Some(true)),
    .Str("polkadot-1003000"),
])
let encoded: Vec<u8> = scale_codec.encode_value(schema, val)?
scale_codec.validate_type(schema, encoded.view_of(), scale_codec.ScaleLimits.default())?
let decoded: scale_codec.ScaleValue = scale_codec.decode_value(schema, encoded.view_of(), scale_codec.ScaleLimits.default())?
```

## Parity & Coverage vs Upstream (`parity-scale-codec 3.8.0`)

| Feature / Area | `scale_codec` `v0.1.0` | Upstream `parity-scale-codec 3.8.0` | Notes |
|---|---|---|---|
| Compact Integers (`u8`/`u16`/`u32`/`u64`/`u128`) | Complete (`compact.blood`, all 4 modes, `0` alloc) | Complete (`Compact<T>`, `CompactLen`) | Both unconditionally reject non-minimal encodings, zero MSBs, and target-width overflow |
| 128-bit Integers (`u128` / `i128`) | Complete (`U128` / `I128` `{ lo: u64, hi: u64 }`) | Native Rust `u128` / `i128` | Identical LE byte layout & 17-byte max compact encoding |
| LE Fixed Primitives (`u8..u64`, `i8..i64`, `f32`, `f64`, `bool`) | Complete (`ScaleReader`, `SliceScaleWriter`, `ScaleWriter`) | Complete (`Encode` / `Decode`) | Strict `bool` (`0`/`1`), hardware unaligned LE loads/stores |
| Special 1-byte `Option<bool>` | Complete (`read_option_bool` / `write_option_bool`) | Complete (`OptionBool` shim type) | `0x00=None`, `0x01=Some(true)`, `0x02=Some(false)`; rejects `>= 0x03` |
| `Option<T>`, `Result<T, E>`, Enums | Complete (`read_option_tag`, `read_result_tag`, `read_enum_tag`) | Complete (`Option<T>`, `Result<T, E>`, `#[derive]`) | `Option`: `0=None/1=Some`; `Result`: `0=Ok/1=Err`; explicit variant indices in `ScaleType.Variant` |
| `Vec<u8>`, `String`, `[u8; N]`, `Vec<T>` | Complete (zero-copy views + SIMD UTF-8 + owned helpers) | Complete (`Vec<T>`, `String`, `[T; N]`) | `read_bytes_view` & `read_str_view` validate & borrow with `0` allocations |
| `DecodeAll` (0 Trailing Bytes) | Complete (`ScaleReader.finish()`) | Complete (`DecodeAll::decode_all`) | Enforced automatically by `validate_type` & `decode_value` |
| Anti-DoS Limits | Complete (`ScaleLimits`: bytes, items, recursion depth) | `DecodeLimit` (depth), `DecodeWithMemLimit` | Checked atomically prior to allocation |
| Dynamic Schema (`ScaleType`/`ScaleValue`) | Complete (`dynamic.blood`, zero-alloc `validate_type`) | External (`scale-value` / `scale-info`) | Built-in runtime schema inspection, validation, decode, and encode |
| BitVec (`bit-vec`) & Derive Macro | Out of scope for pure wire codec `v0.1.0` | Optional `bit-vec` & `derive` features | Blood `v0.0.26` does not use Rust proc-macros; explicit cursor & dynamic codecs cover all wire types |
| Memory Safety & Purity | `caps: []`, `0 unsafe`, `0` external deps | `#![no_std]` + `alloc` (`unsafe` slice/transmute fast paths) | Both freestanding `wasm32-unknown-unknown` with `0` host imports |

## Known Limitations

- `scale_codec` `v0.1.0` does not implement Substrate's optional `bitvec` (`BitVec<u8, Msb0/Lsb0>`)
  extension or compile-time derive macros; typed structs/enums use the zero-allocation
  `ScaleReader` / `SliceScaleWriter` cursors or the runtime `ScaleType` / `ScaleValue` dynamic
  codec.
- `U128` and `I128` focus on wire codec operations (`from_le_bytes`, `to_le_bytes`,
  `leading_zeros`, `cmp_val`, compact encoding/decoding) rather than general-purpose 128-bit
  arithmetic.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `parity-scale-codec` 3.8.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`8619487839970345964`), ABBA interleaving, and `5×` liveness gates. Full harness and all 270 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 270-scale-codec Benchmark Workload (Polkadot / Substrate SCALE v3)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.326 ms/call | 0.516 ms/call | **Blood 1.59× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1880 KiB | 2196 KiB | -14% |
| **Native ELF binary** (stripped release) | 157.1 KiB | 314.4 KiB | -50% |
| **Release build time** (cold) | 2.2s | 6.1s | 2.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.358 ms/call | 1.154 ms/call | **Blood 3.22× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 22.7 KiB / **8.9 KiB** | 32.4 KiB / 12.8 KiB | -30% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 19.0 KiB / **8.4 KiB** | 29.0 KiB / 13.1 KiB | -36% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=50 executed=50 passed=50 failed=0 skipped=0 refused=0` (0.96s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.59× faster natively** (`0.326 ms` vs `0.516 ms`) and **Blood is 3.22× faster in WASM32** (-36% `Oz` gz), with `0 unsafe`, `caps: []`, -50% native ELF, and -14% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
Upstream attribution and Polkadot / Substrate SCALE v3 references are documented in
[`NOTICE.md`](NOTICE.md).
