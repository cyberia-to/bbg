---
title: bbg on the hemera 0.4 tier — 2026-12-22
tags: bbg, audit, hemera
crystal-type: entity
crystal-domain: cyber
---

# bbg on the hemera 0.4 tier — 2026-12-22

bbg's `rs/` and `cli/` build and pass their suites against hemera 0.4, with lens 0.2.0, nox 0.3.0 and zheng 0.4.0. Both lockfiles resolve `--locked` at the revisions below. This is the evidence behind bbg#55. The owner's word for the move, 2026-12-21: move the stack to hemera 0.4 now; changing hashes is fine.

## stand

The tier wrapper is `~/cyber/soft3/.worktrees/tier-0.4/`. bbg resolves its siblings by relative path, `../../<repo>`. The revisions:

| sibling | revision | branch |
|---|---|---|
| bbg | f080355000 | feat/hemera-0.4-tier |
| hemera | a4bd45d523 | feat/hemera-0.4-tier (hemera#28) |
| lens | 719b2226b3 | feat/hemera-0.4-tier (lens#43) |
| nox | a3ef651ce5 | feat/hemera-0.4-tier (nox#47) |
| zheng | 5b7f8ba74f | feat/hemera-0.4-tier (zheng#82) |
| strata | 942acdcf72 | detached |
| neuron | cec2b8e901 | detached |

- strata's checkout carries three local edits outside bbg's closure: `kuro/cli/src/main.rs`, `kuro/rs/tower.rs` and `nebu/rs/proptests.rs`, a test file that bbg does not build.
- zheng's checkout had uncommitted edits at the time of the run, so the zheng row names the last pushed head.
- Host: galapot (M4 Max), `rustc 1.98.0 (88d9e12ae 2026-08-18)` and `cargo 1.98.0`.

## lock deltas

- lens#43 moves `cyber-lens-binius` from 0.1.1 to 0.2.0, because binius re-exports the changed `Opening` enum.
- Each bbg lockfile changes by that one line: `cargo metadata --offline` locks one package. Nothing else moves.

## executed checks

| command (from `bbg/`) | result |
|---|---|
| `cd rs && cargo test --locked` | 140 passed, 0 failed, 0 ignored in 19 suites; exit 0; zero warnings |
| `cd rs && cargo test --locked --all-features` | 220 passed, 0 failed, 0 ignored; exit 0; zero warnings |
| `cd cli && cargo check --locked` | exit 0; zero warnings |
| `cd cli && cargo test --locked` | 17 passed, 0 failed in 1 suite; exit 0; zero warnings |

## the hash under the root

- `rs/src/root.rs` (`compress4`) calls hemera's permutation directly. It builds a width-16 state from `[a ‖ b ‖ 0⁸]`, permutes it in place and keeps the first four elements.
- hemera 0.4 keeps width 16 (rate 8, capacity 8), so the call compiles unchanged. Only the rounds under it change: 60 = 6 + 48 + 6 instead of 0.3's 24.
- The tests of the root fold pass on 0.4:
  - `root::tests::root_is_the_hemera_fold_over_the_ordered_leaves`
  - `root::tests::compress_is_order_sensitive`
  - `root::tests::root_binds_every_leaf`
  - `tests/root_vectors.rs`
  - `tests/positions.rs`
- These suites recompute their vectors from the linked hemera, so every root value is new. Their structure, the order sensitivity and every leaf's binding, still holds.

## counts in the pages

- The pages state constraints on hemera 0.4's own count: ~1,440 per permutation (960 for the 240 x⁷ S-boxes, ~480 for the linear layers), from hemera `specs/README.md` and `docs/explanation/parameters.md`.
- Recomputed on that count:
  - per cyberlink: ~208,900, a ratio of ~65x against polynomial state (`docs/explanation/why-polynomial-state.md`);
  - the private transaction circuit: ~4,628 (`specs/privacy.md`);
  - the 20-sample DAS verify: ~922K, ~307x over the algebraic ~3K (`specs/data-availability.md`);
  - a historical query: ~138K (`specs/temporal.md`);
  - the NMT walk: ~184K (`roadmap/verifiable-query.md`).

Logs: `/tmp/bbg-rs-test.log`, `/tmp/bbg-rs-allf.log`, `/tmp/bbg-cli-check.log`, `/tmp/bbg-cli-test.log`.
