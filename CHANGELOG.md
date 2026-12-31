# Changelog

All notable changes to `i_overlay` will be documented in this file.

## [v0.1.0] - 2026-12-31

### Added
- Pure Blood `v0.0.26` port of `i_overlay 9.5.0` (`caps: []`, `0 unsafe`, zero external dependencies, freestanding `wasm32-unknown-unknown` compatible).
- Exact 128-bit integer arithmetic (`U128`, `I128`, `mul_i64_wide`, `cross_i64`, `dot_i64`, `u128_div_round_nearest`) backed by `std.u64.mul_hi` / `mul_wide` with zero floating-point drift and zero overflow across full `i32` coordinates.
- Zero-allocation (`@budget(max_heap_allocs: 0)`) geometric predicates: `orient`, `segments_intersect`, `contour_area2`, `contour_is_ccw`, `point_winding_number`, `point_in_contour`, `apply_fill_rule`, `apply_overlay_rule`, and `overlay_rule_is_fill_top`.
- Sweep-line segment splitting (`split_segments`) with spatial Y-bucket pruning for large segment sets, collinear overlap merging, and adaptive `SnapRadius` snap-rounding consistency.
- Array-backed AVL tree + min-heap expiration (`SweepTree`) and cache-local `ScanList` for exact winding-number propagation across all 4 `FillRule`s (`EvenOdd`, `NonZero`, `Positive`, `Negative`) and all 7 `OverlayRule`s (`Subject`, `Clip`, `Intersect`, `Union`, `Difference`, `InverseDifference`, `Xor`).
- Flat CSR `OverlayGraph` construction, sharpest-turn contour extraction, collinear vertex cleanup, sweep-line hole-to-outer-shape binding (`bind_holes`), self-intersection `simplify`, and power-of-two `FloatPointAdapter` / `FloatOverlay`.
- Comprehensive test suite covering upstream `i_overlay 9.5.0` boolean, fill-rule, orientation, simplify, star, concave C-shape, checkerboard, large 18×18 grid, and `FloatOverlay` cases, `@budget(max_heap_allocs: 0)` proofs, and `std.Tape` property/fuzz tests for exact area conservation and boolean identities.
