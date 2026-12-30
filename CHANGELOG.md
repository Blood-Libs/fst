# Changelog

All notable changes to `fst` are documented in this file.

## [0.2.0] - 2026-12-30

### Performance
- **Builder (`builder.blood`, `node.blood`, `encoding.blood`):**
  - Replaced `Registry` per-cell `BuilderNode` heap copies with inline `Copy` `RegistryCell` (`t0` inline + lazy `extra_idx` overflow buffer reused on eviction), power-of-two bitmask bucketing, and unrolled `mru_size == 2` hot path.
  - Replaced popping `UnfinishedNodes` frames with a cursor-backed reusable stack and eliminated per-key `last_key` copies via single-pass read-only ordering verification before mutating outputs.
  - Added fast 1/2/4-byte and single-load masked `load_u64_le` decoding in `unpack_uint_fast`/`unpack_uint_checked`, unrolled `pack_uint_in` (`push_u16_le`/`push_u24_le`/`push_u32_le`/`push_u64_le`), `push_bytes` 256-byte jump-table emission, and `@overflow(wrap)` annotations across provably non-overflowing hot paths.
- **Direct Lookup & Streaming (`raw.blood`, `node.blood`):**
  - Rewrote `RawFst.get` and `RawFst.contains_key` as direct zero-`Node`-struct byte-level walks (4-op `OneTransNext`, input-first `OneTrans`, skipped intermediate `final_output` decoding, and SIMD `std.bytes.find_byte` for `9..=32` edges).
  - Redesigned `RawStream` around a 56-byte cache-line-sized `Copy` `FastFrame` cursor stack, O(1) `std.bytes.Bytes` key truncation, `OneTransNext`/`OneTrans` suffix-chain collapsing in `AlwaysUnbounded`, and zero-allocation `raw_stream_advance_in_place`.
- **Automata (`automaton.blood`, `raw.blood`):**
  - Added register-packed 2-bit Wagner-Fischer DP for ASCII `Levenshtein` queries (`len <= 31`, `max_dist <= 2`), auto-promoting to an O(1) `live_mask` bitset and using a 1-bit De Bruijn `ctz_u64` exact-suffix walk directly on FST bytes.
  - Added monotone DAG dead-subtree memoization (`dead_bound`), register-hoisted `AnyTrans` scanning, and zero-allocation speculative `OneTransNext`/`OneTrans` chain probing for unbounded `Subsequence` queries, plus `std.bytes.find_byte` acceleration for `is_subsequence`.
- **Multi-FST Set Operations (`ops.blood`, `raw.blood`):**
  - Replaced `BinaryHeap<OpSlot>` key-cloning pops with zero-allocation in-place stream advancement, a heapless 2-way merge fast path (`K == 2`), and an index-only min-heap for `K != 2`.
  - Converted `FstSet.is_disjoint` and `FstSet.is_subset` to zero-allocation lockstep traversal.

### Added
- Regression tests covering `ctz_u64`, fast ASCII Levenshtein edge cases (`d=0/1/2`, `m=0/31`, UTF-8 vs byte mode), `Subsequence` DAG memoization and early-stop streams, `OpStream` 0/1/2/3/5-way edge cases, and `RawBuilder` error recovery / MRU eviction reuse.

## [0.1.0] - 2026-12-30

### Added
- Initial pure-Blood implementation of BurntSushi/fst v3 binary format (`RawFst`, `FstMap`, `FstSet`, `RawBuilder`, `MapBuilder`, `SetBuilder`, `RangeQuery`, `Automaton`, `OpBuilder`, `OpStream`) with `caps: []` and zero `unsafe`.
