# Changelog

All notable changes to `scale_codec` (`Blood-Libs/scale-codec`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Constants, Limits & Error Taxonomy (`error.blood`):**
  - Complete Polkadot / Substrate SCALE v3 wire constants, `ResultTag` (`Ok=0x00`, `Err=0x01`),
    anti-DoS `ScaleLimits` (`default`, `strict`, `unlimited`), and `@derive(Copy, Eq, Show)`
    `ScaleError` covering EOF, trailing bytes (`DecodeAll`), non-canonical compact encodings,
    target-width overflow, invalid bool/option/option-bool/result/enum tags, invalid UTF-8,
    resource limits, buffer sizing, and dynamic schema errors.
- **128-Bit Integers & SCALE Compact Codec (`compact.blood`):**
  - `@derive(Copy, Eq, Show)` `U128 { lo: u64, hi: u64 }` and `I128 { lo: u64, hi: u64 }` with
    `from_u64`, `from_u32`, `from_i64` (sign-extending), `from_le_bytes`, `to_le_bytes`,
    `from_le_slice`, `write_le_slice`, `leading_zeros`, and unsigned ordering `cmp_val`.
  - Exact length helpers `compact_len_u{8,16,32,64,128}`, zero-alloc slice encoders
    `encode_compact_u{8,16,32,64,128}_into`, and strict decoders
    `decode_compact_u{8,16,32,64,128}` / `*_at` covering all 4 SCALE Compact modes (`0b00`,
    `0b01`, `0b10`, `0b11`) with unconditional rejection of non-minimal encodings and overflows.
- **Zero-Allocation `ScaleReader` (`reader.blood`):**
  - `@derive(Copy)` sequential reader over `[u8]` with atomic cursor error semantics, strict
    `read_bool`, 1-byte `read_option_bool`, `read_option_tag`, `read_result_tag`,
    `read_enum_tag`, all LE primitives (`u8..u128`, `i8..i128`, `f32`, `f64`), compact integers,
    `read_vec_len`, zero-copy `read_fixed_bytes` / `read_bytes_32` / `read_bytes_view`, SIMD
    UTF-8 validated `read_str_view`, owned `read_bytes_vec` / `read_string`, and exact-consumption
    `finish()` (`DecodeAll::decode_all`).
- **Canonical Wire Writers (`writer.blood`):**
  - Zero-allocation `SliceScaleWriter` (`mut [u8]`) and growable `ScaleWriter`
    (`std.bytes.Bytes`) supporting all SCALE primitives, compact integers, `Option<bool>`,
    `Option`, `Result`, enum tags, fixed byte arrays, length-prefixed bytes, and UTF-8 strings.
- **Dynamic Runtime Schema Codec (`dynamic.blood`):**
  - `ScaleType`, `ScaleField`, `ScaleVariant`, `ScaleValue`, `validate_schema`, zero-allocation
    wire validator `validate_type` / `validate_type_reader`, `decode_value`, and `encode_value`.
- **Verification Suite (`compact_tests.blood`, `codec_dynamic_tests.blood`, `budget_property_tests.blood`):**
  - 50 BIR VM tests covering all official Polkadot SCALE Compact vectors (`0` through
    `u128::MAX`), non-canonical rejection across all 4 modes and 5..16-byte MSBs, 1-byte
    `Option<bool>`, `Option<T>`, `Result<T, E>`, upstream multi-script UTF-8 vectors,
    `DecodeAll` trailing-byte rejection, anti-DoS limits, Substrate 5-variant extrinsic
    round-trips, dynamic schema codecs, `@budget(max_heap_allocs: 0)` proofs, `std.Tape`
    property tests, and zero-trap fuzzing.
