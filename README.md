# fst

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/fst/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/fst/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/fst@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/fst/](https://blood-libs.github.io/fst/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Core, Math & Systems

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 3.797 ms | 8.868 ms | **Blood 2.34× faster** |
| WASM32 `Oz` gz | 60.7 KiB | 52.4 KiB | +16% |
| Native ELF / RSS | 287.1 KiB / 2684 KiB | 394.0 KiB / 7708 KiB | -27% ELF |
| LLVM Tests | 24/24 passed (4.79s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

A pure-Blood (`v0.0.26`) implementation of **Finite State Transducers** (`FstMap`, `FstSet`,
`RawFst`) — compact, lexicographically ordered, prefix- and suffix-compressed deterministic
minimal automata over `[u8]` with incremental construction, zero-copy querying, range and
O(|p| + k) prefix streaming, fuzzy search automata (**Levenshtein**, **Subsequence**,
**Prefix**, **Str**, and boolean combinators), and multi-FST streaming set operations,
inspired by [`BurntSushi/fst`](https://github.com/BurntSushi/fst).

- **Pure & portable (`caps: []`, `0 unsafe`, zero external dependencies, zero I/O):** runs
  identically on native targets, the Blood BIR VM, and freestanding
  `wasm32-unknown-unknown`.
- **Incremental minimal construction (Daciuk / Mihov-Maurel):** streams lexicographically
  ordered keys with additive `u64` output pushing (`out(prefix) + out(suffix) == val`) and
  suffix deduplication via either a deterministic bounded MRU cache (`10_000 × 2` default)
  or an exact zero-eviction table (`MapBuilder.new_minimal()` / `SetBuilder.new_minimal()`).
- **Compact v3 binary layout:** supports `EmptyFinal`, `OneTransNext`, `OneTrans`, and
  `AnyTrans` node encodings, 6-bit inline `COMMON_INPUTS` frequency packing, minimal-byte
  delta addresses and outputs, O(1) 256-byte jump indices for nodes with `> 32` transitions,
  and Snappy-style masked Castagnoli CRC32C checksums (`std.hash.crc32c`).
- **Trap-free on untrusted bytes:** `FstMap.from_bytes` / `FstSet.from_bytes` /
  `RawFst.from_bytes` validate header, version, footer, CRC32C checksum, and full reachable
  DAG structure (bounds, strictly decreasing addresses, strictly sorted transitions, and
  jump-table consistency). Even `from_bytes_unverified` decodes every node and transition
  with full bounds checks so arbitrary corrupted inputs never trap or loop.
- **Unicode-accurate Levenshtein automaton without state explosion:** evaluates exact
  RFC 3629 UTF-8 scalar edit distance (or raw byte edit distance via `levenshtein_bytes`)
  at any distance `d = 0, 1, 2, ...` with inline stack DP rows (zero heap allocations per
  transition for queries `<= 31` chars) and sound lead-byte pruning — including multi-byte
  UTF-8 characters sharing a lead byte (e.g., `☃`, `★`, `€`).

## Installation

Add `fst` to your Blood package:

```sh
blood pkg add github:Blood-Libs/fst@v0.2.0
```

Or declare it in `package.blood`:

```blood
Package {
    name: "my_app"
    caps: []
    deps: [
        Dep {
            name: "fst"
            source: .Git { url: "https://github.com/Blood-Libs/fst.git", tag: "v0.2.0" }
        }
    ]
}
```

## Quick Start

### Build, Serialize, Validate, and Query an `FstMap`

```blood
let b: fst.MapBuilder = fst.MapBuilder.new()
b.insert_str("feb", 2u64)?
b.insert_str("jan", 1u64)?
b.insert_str("jul", 7u64)?
b.insert_str("jun", 6u64)?
b.insert_str("mar", 3u64)?
b.insert_str("may", 5u64)?

let bytes: Vec<u8> = b.finish()
let map: fst.FstMap = fst.FstMap.from_bytes(move bytes)?

assert map.get_str("jun") == .Some(6u64)
assert map.get_str("aug") is .None
assert map.len() == 6u64

// O(|p| + k) direct prefix jump:
let j_entries: Vec<fst.StrEntry> = map.prefix_str("j").collect_strs(map)?
// [("jan", 1), ("jul", 7), ("jun", 6)]

// Lexicographic range query:
let mid: Vec<fst.StrEntry> = fst.RangeQuery.new()
    .ge_str("jan")
    .lt_str("mar")
    .stream_map(map)
    .collect_strs(map)?
// [("jan", 1), ("jul", 7), ("jun", 6)]
```

### Fuzzy Search: `Levenshtein`, `Subsequence`, and Boolean Combinators

```blood
let set: fst.FstSet = fst.FstSet.from_sorted_strs([
    "fa", "fo", "fob", "focus", "foo", "food", "foul", "☃snowman☃",
])?

// Unicode-scalar Levenshtein within edit distance 1 of "foo":
let near: Vec<str> = set
    .search(fst.Automaton.levenshtein("foo", 1u32))
    .collect_strs(set)?
// ["fo", "fob", "foo", "food"]

// Multi-byte Unicode edit distance (distance 3 from "snoman"):
let snow: Vec<str> = set
    .search(fst.Automaton.levenshtein("snoman", 3u32))
    .collect_strs(set)?
// ["☃snowman☃"]

// Subsequence matching (fzf-style):
let sub: Vec<str> = set
    .search(fst.Automaton.subsequence("fu"))
    .collect_strs(set)?
// ["focus", "foul"]

// Composable boolean combinators: Union, Intersection, Complement, StartsWith
let query: fst.Automaton = fst.Automaton.levenshtein("foo", 1u32)
    .intersection(fst.Automaton.prefix("fo"))
let both: Vec<str> = set.search(move query).collect_strs(set)?
// ["fo", "fob", "foo", "food"]
```

### Multi-FST Streaming Set Operations (`OpBuilder`)

```blood
let m1: fst.FstMap = fst.FstMap.from_sorted_strs([
    fst.StrEntry.new("a", 1u64),
    fst.StrEntry.new("b", 2u64),
    fst.StrEntry.new("c", 3u64),
])?
let m2: fst.FstMap = fst.FstMap.from_sorted_strs([
    fst.StrEntry.new("b", 10u64),
    fst.StrEntry.new("c", 20u64),
    fst.StrEntry.new("d", 30u64),
])?

// Streaming O(N log K) union with value merge directly into a new compressed FstMap:
let merged: fst.FstMap = fst.OpBuilder.new()
    .add_map(m1.clone())
    .add_map(m2.clone())
    .union()
    .into_map(fst.merge_sum)?

assert merged.get_str("b") == .Some(12u64)
assert merged.get_str("d") == .Some(30u64)

// Also supports `.intersection()`, `.difference()`, `.symmetric_difference()`,
// and filtered/prefix input streams via `.add_map_search`, `.add_map_prefix`, `.add_set_filtered`.
```

## Parity Matrix vs `BurntSushi/fst`

| Feature | `BurntSushi/fst` | `Blood-Libs/fst` | Notes |
|---|---|---|---|
| Incremental FST builder (`MapBuilder`, `SetBuilder`, `RawBuilder`) | Yes | Yes | Output pushing, strict lexicographic validation, `OutOfOrder` / `DuplicateKey` |
| Bounded MRU suffix registry (`10_000 × 2`) | Yes | Yes | Lazy initial sizing + configurable `with_registry` + exact `new_minimal()` |
| FST v3 binary encoding (`EF`/`OTN`/`OT`/`AT`, `COMMON_INPUTS`, delta addrs, 256B jump index) | Yes | Yes | Wire-compatible v3 layout + masked Castagnoli CRC32C checksum |
| Safe untrusted-bytes validation | Partial (`Fst::new` can panic on corrupt body) | Full | `from_bytes` validates CRC32C + full DAG structure; `from_bytes_unverified` is trap-free |
| Exact `get`, `contains`, `get_key` (reverse monotonic lookup) | Yes | Yes | O(\|key\|) lookup, zero copy of FST buffer |
| Ordered streams, `range(ge/gt, le/lt)`, `RangeQuery`, `prefix(p)` | Yes | Yes | `prefix` jumps directly to the prefix node in O(\|p\| + k) |
| Search automata: `Always`, `Str`, `Prefix`, `Subsequence` | Yes | Yes | Zero-allocation state machines |
| Search automaton: `Levenshtein` (UTF-8 scalars & raw bytes) | Yes (DFA, state limit) | Yes | Exact RFC 3629 UTF-8 + byte mode, any distance, no state-table explosion |
| Boolean combinators: `Union`, `Intersection`, `Complement`, `StartsWith` | Yes | Yes | Arbitrary nesting via recursive `Automaton` enum |
| Multi-FST streaming `OpBuilder` (`union`, `intersection`, `difference`, `symmetric_difference`) | Yes | Yes | O(N log K) min-heap streaming with `IndexedValue` merge & `into_map`/`into_set` |
| Zero-copy set predicates (`is_disjoint`, `is_subset`, `is_superset`) | Yes | Yes | Lockstep streaming without cloning sets |
| `io::Write` streaming to disk / `mmap` | Yes (host I/O) | Out of scope | Pure in-memory `caps: []` design (`Vec<u8>` / `[u8]`) for native + Wasm portability |
| Regex automaton (`fst-regex`) | Separate crate | Not included | Kept out of core; boolean combinators + Levenshtein/Subsequence cover fuzzy search |

## Known Limitations

- **In-memory pure buffers (`caps: []`):** This library intentionally performs zero file
  or OS I/O (`caps: []`) so it runs everywhere, including freestanding `wasm32-unknown-unknown`.
  Callers can read/write the `Vec<u8>` produced by `finish()` using their own storage layer.
- **Regex automata:** Regular-expression FST search (separate `fst-regex` crate upstream)
  is not included in `v0.1.0`.
- **Stream cursor API:** Because Blood structs do not store borrowed slice references,
  `Stream.next(map)`, `RangeStream.next(map)`, and `SetStream.next(set)` borrow the parent
  FST on each step (avoiding any copy of the underlying FST buffer). `OpBuilder` takes
  ownership (or `.clone()`) of participating FSTs so multi-stream merges can iterate freely.
- **Legacy v1/v2 checksumless FSTs:** Reading v1/v2 FSTs skips CRC32C verification (and
  `verify()` returns `Error.ChecksumMissing`), matching `BurntSushi/fst`. Newly constructed
  FSTs always emit v3 with a masked Castagnoli CRC32C checksum.

## Verification

```sh
blood check
blood test --engine vm
blood test --engine native
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `BurntSushi/fst` 0.4.7 using identical fixtures, identical FNV-1a 64-bit output checksums (`763457661514701460`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Build two in-memory FST maps (5,000 + 1,500 sorted keys), run 2,000 point lookups, 20 range queries, 20 subsequence queries, 15 Levenshtein distance-1/2 DFA queries, plus streaming multi-FST `union` and `intersection`.

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 3.797 ms/call | 8.868 ms/call | **Blood 2.34× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2684 KiB | 7708 KiB | -65% |
| **Native ELF binary** (stripped release) | 287.1 KiB | 394.0 KiB | -27% |
| **Release build time** (cold) | 3.2s | 5.3s | 1.7× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 5.101 ms/call | 11.786 ms/call | **Blood 2.31× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 161.2 KiB / **71.0 KiB** | 117.9 KiB / 56.5 KiB | +26% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 104.7 KiB / **60.7 KiB** | 92.5 KiB / 52.4 KiB | +16% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=24 executed=24 passed=24 failed=0 skipped=0 refused=0` (4.79s) | — | 0 failed, 0 refused |

> **Honest note:** In `v0.2.0`, an inline `Copy` registry, direct byte-level zero-struct lookups, 2-bit register-packed Levenshtein DP with De Bruijn `ctz` suffix walks, DAG `dead_bound` subsequence pruning, and heapless 2-way set ops flipped the lead against Andrew Gallant's `BurntSushi/fst` to **Blood 2.34× faster natively** (`3.797 ms` vs `8.868 ms`) and **2.31× faster in WASM32**, while using **-65% Peak RSS** (`2684` vs `7708 KiB`) and -27% ELF.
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

## License and Credits

Licensed under the [MIT License](LICENSE). Inspired by [`BurntSushi/fst`](https://github.com/BurntSushi/fst)
by Andrew Gallant; see [NOTICE.md](NOTICE.md) for full upstream attribution and academic
references.
