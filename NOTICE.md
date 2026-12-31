# NOTICE

`i_overlay` is an independent, clean-room pure Blood implementation of exact 2D
polygon boolean operations over integer coordinates with a floating-point
scaling adapter.

## Upstream Reference Studied

- **Project:** `iShape-Rust/iOverlay` — crate `i_overlay` `9.5.0`
  - **Repository:** <https://github.com/iShape-Rust/iOverlay>
  - **Crates.io `i_overlay 9.5.0` VCS SHA (`.cargo_vcs_info.json`):** `84c5fb14931eebbdcf52175daa81b206fadbdfce`
  - **Original Author / Copyright:** Nail Sharipov (`nailxsharipov@gmail.com`) and contributors
  - **Original License:** Dual-licensed under MIT OR Apache-2.0

## Algorithms & Semantics Implemented

- **Core Types & Rules (`types.blood`):** `IntPoint`, `FloatPoint`, `IntContour`, `IntShape`, `IntShapes`, `FloatContour`, `FloatShape`, `ShapeType`, `FillRule` (`EvenOdd`, `NonZero`, `Positive`, `Negative`), `OverlayRule` (`Subject`, `Clip`, `Intersect`, `Union`, `Difference`, `InverseDifference`, `Xor`), `ContourDirection` (default CCW outer, CW holes), and `IntOverlayOptions`.
- **Exact 128-Bit Predicates (`wide128.blood`, `geom.blood`):** Overflow-free 128-bit signed/unsigned arithmetic using `std.u64.mul_hi`/`mul_wide`, `orient`, `segments_intersect`, exact rational intersection rounding with adaptive `SnapRadius`, wrapping double-area `contour_area2`/`shape_area2`, and zero-allocation point-in-polygon winding checks.
- **Planar Arrangement & Sweep (`split.blood`, `sweep_tree.blood`, `fill.blood`):** Input collinear/spike filtering, segment sorting and overlap merging, dual-mode intersection splitting (list sweep for small inputs, spatial Y-bucket sweep for large inputs), array-backed AVL + min-heap expiration `SweepTree`, and exact winding propagation across all fill and overlay rules.
- **Graph Extraction & Hole Binding (`extract.blood`, `bind.blood`, `overlay.blood`):** Flat CSR adjacency graph construction, sharpest-turn `NearestVec` contour traversal, cyclic collinear vertex pruning, sweep-line hole-to-outer-shape binding, self-intersection `simplify`, and power-of-two `FloatPointAdapter` / `FloatOverlay`.

This repository contains no code copied verbatim from any upstream Rust source;
all Blood source files are original implementations written in Blood `v0.0.26`
and licensed under the MIT License (see `LICENSE`).
