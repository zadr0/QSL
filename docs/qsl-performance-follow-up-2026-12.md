# QSL v0.4.0 performance follow-up

Experimental results collected on 2026-12-11. This note does not change the stock codec, wire format, or crate versions. Timings are local CPU measurements, not end-to-end application results.

## Stock QSL: packed validation

An experimental single-byte padding check was compared with the checked runtime at v0.4.0 (base revision ed71c98361edb34fc69e99fa35b87c9bc73429ea). In a spread workload across 5,000 groups, packed-decode p95 moved from 103.77 to 77.94 ns in the initial 12 pairs. The independent 24-pair check measured 104.19 to 78.38 ns. Across three seeds, all 754,542 oracle cases agreed between each variant and the baseline. However, first use in a fresh process slowed down and mixed validation did not reliably preserve p99 after cache pressure. The candidate is not being promoted.

## QSL native LLVM generator: optional UTF-8 path

The optional --utf8=hybrid mode was compared with the previous checked native LLVM-generated codec, not with high-level stock QSL. Figures below are per-row amortized batch timings, in ns/string.

| Input | p95 scalar → hybrid | p99 scalar → hybrid |
| --- | ---: | ---: |
| Mixed, 31 sets × 512 strings | 131.50 → 71.45 | 226.85 → 143.54 |
| Cold mixed | 172.04 → 112.68 | 293.18 → 230.12 |
| Large mixed working set (331 MiB) | 155.93 → 103.04 | 281.19 → 201.83 |
| Cold short ASCII batches | — | 315.06 → 358.53 |

Ten alternating ABBA/BAAB pairs were used. Each SSE2 and SSSE3 validator agreed with the standard UTF-8 checker on 25,722,354 inputs; all 29 ABI exports and the default generated output were preserved. Windows PE files were built and inspected, not executed. Because cold short ASCII can regress, the hybrid generator is opt-in only. These results do not justify changing the default or replacing the stock QSL runtime in production.
