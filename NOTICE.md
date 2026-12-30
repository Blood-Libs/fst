# Third-Party Notices and Attribution

This package (`fst`) is an independent, clean-room implementation of Finite State
Transducers (`FstMap`, `FstSet`, `RawFst`), incremental Daciuk / Mihov-Maurel
minimization, v3 compact binary encoding with masked Castagnoli CRC32C checksums,
ordered range/prefix streams, search automata (including Unicode-scalar and byte-level
Levenshtein, Subsequence, Prefix, Str, and boolean combinators), and multi-FST
streaming set operations written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`,
zero I/O, zero external dependencies, compatible with native targets, the Blood BIR VM,
and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

- **Project:** `fst` (`BurntSushi/fst`)
- **Repository:** <https://github.com/BurntSushi/fst>
- **Commit studied:** `5907b47` (`5907b4739793b3d5d7061eaa3f85274e09769d6a`)
- **Original License:** Dual-licensed under MIT License and The Unlicense
- **Original Author:** Andrew Gallant (`BurntSushi`)

The incremental transducer construction algorithm, output-pushing monoid algebra,
bounded MRU suffix deduplication registry, FST v3 compact binary node layout
(including common-input frequency tables, delta-encoded addresses, 256-byte jump
indices, and Snappy-style masked CRC32C checksums), range-query semantics, multi-FST
streaming set operations, and upstream regression test cases were studied from
`BurntSushi/fst` and re-implemented idiomatically in pure Blood with full structural
validation and trap-free decoding on arbitrary untrusted byte buffers.

## Academic Algorithms Referenced

- Jan Daciuk, Stoyan Mihov, Bruce W. Watson, and Richard E. Watson (2000),
  *Incremental Construction of Minimal Acyclic Finite-State Automata*, Computational
  Linguistics 26(1):3–16.
- Stoyan Mihov and Denis Maurel (2000),
  *Direct Construction of Minimal Acyclic Subsequential Transducers*, CIAA 2000,
  LNCS 2088:217–229.
