# fst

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
blood pkg add github:Blood-Libs/fst@v0.1.0
```

Or declare it in `package.blood`:

```blood
Package {
    name: "my_app"
    caps: []
    deps: [
        Dep {
            name: "fst"
            source: .Git { url: "https://github.com/Blood-Libs/fst.git", tag: "v0.1.0" }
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

## License and Credits

Licensed under the [MIT License](LICENSE). Inspired by [`BurntSushi/fst`](https://github.com/BurntSushi/fst)
by Andrew Gallant; see [NOTICE.md](NOTICE.md) for full upstream attribution and academic
references.
