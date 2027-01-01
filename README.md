# i_overlay

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/i-overlay/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/i-overlay/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/i-overlay@v0.1.0 --name i_overlay`
> **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

> CI-verified on BIR VM + native LLVM x86_64. Benchmark vs Rust `1.101` queued for suite `v0.34.0`.
<!-- blood-libs:header:end -->

Pure **Blood `v0.0.26`** port of [`i_overlay 9.5.0`](https://github.com/iShape-Rust/iOverlay) — exact 2D polygon boolean operations (`Union`, `Intersect`, `Difference`, `InverseDifference`, `Xor`, `Subject`, `Clip`), self-intersection simplification, and floating-point coordinate scaling.

- **100% pure Blood:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only)
- **Freestanding `wasm32-unknown-unknown` compatible** (zero host imports)
- **Exact 128-bit geometric predicates** (`std.u64.mul_hi` / `mul_wide`, zero overflow, zero floating-point drift)
- **Zero-allocation hot predicates** verified with `@budget(max_heap_allocs: 0)`

## Winding Convention

Matches `i_overlay 9.5.0` defaults in standard Cartesian coordinates (Y-up):
- **Outer boundaries:** Counter-clockwise (`contour_area2 > 0`, winding `+1`)
- **Holes:** Clockwise (`contour_area2 < 0`, winding `-1`)
- Configurable via `IntOverlayOptions { output_direction: .Clockwise, .. }`

## Quick Start

### Integer Boolean Overlay

```blood
let subj: Vec<i_overlay.IntContour> = [
    i_overlay.IntContour.from_slice([
        i_overlay.IntPoint.new(0i32, 0i32),
        i_overlay.IntPoint.new(10i32, 0i32),
        i_overlay.IntPoint.new(10i32, 10i32),
        i_overlay.IntPoint.new(0i32, 10i32),
    ]),
]
let clip: Vec<i_overlay.IntContour> = [
    i_overlay.IntContour.from_slice([
        i_overlay.IntPoint.new(5i32, 5i32),
        i_overlay.IntPoint.new(15i32, 5i32),
        i_overlay.IntPoint.new(15i32, 15i32),
        i_overlay.IntPoint.new(5i32, 15i32),
    ]),
]

let union_shapes = i_overlay.overlay_contours(subj.view_of(), clip.view_of(), .NonZero, .Union)
let inter_shapes = i_overlay.overlay_contours(subj.view_of(), clip.view_of(), .NonZero, .Intersect)
```

### Reusable `OverlayGraph` (Multiple Rules, Single Sweep)

```blood
let ov = i_overlay.Overlay.from_subj_and_clip(subj.view_of(), clip.view_of())
if ov.build_graph(.EvenOdd) is .Some(graph) {
    let u = graph.extract_shapes(.Union)
    let i = graph.extract_shapes(.Intersect)
    let d = graph.extract_shapes(.Difference)
    let x = graph.extract_shapes(.Xor)
}
```

### Self-Intersection Simplification & `FloatOverlay`

```blood
let bowtie: [i_overlay.IntPoint; 4] = [
    i_overlay.IntPoint.new(0i32, 0i32),
    i_overlay.IntPoint.new(10i32, 10i32),
    i_overlay.IntPoint.new(10i32, 0i32),
    i_overlay.IntPoint.new(0i32, 10i32),
]
let clean = i_overlay.simplify_contour(bowtie, .NonZero) // 2 valid CCW triangles

let fo = i_overlay.FloatOverlay.new()
fo.add_contour([
    i_overlay.FloatPoint.new(0.0, 0.0),
    i_overlay.FloatPoint.new(4.0, 0.0),
    i_overlay.FloatPoint.new(4.0, 4.0),
    i_overlay.FloatPoint.new(0.0, 4.0),
], .Subject)
fo.add_contour([
    i_overlay.FloatPoint.new(2.0, 2.0),
    i_overlay.FloatPoint.new(6.0, 2.0),
    i_overlay.FloatPoint.new(6.0, 6.0),
    i_overlay.FloatPoint.new(2.0, 6.0),
], .Clip)
let float_union = fo.overlay(.Union, .NonZero)
```

## Architecture & Module Layout

| File | Responsibility |
|---|---|
| `types.blood` | `IntPoint`, `FloatPoint`, `IntContour`, `IntShape`, `IntShapes`, `ShapeType`, `FillRule`, `OverlayRule`, `ContourDirection`, `IntOverlayOptions`, `XSegment`, `Segment`, fill bitmasks |
| `wide128.blood` | Exact stack-allocated `U128`/`I128` multiplication, cross/dot products, and 128-bit rounded division via `std.u64.mul_hi`/`mul_wide` |
| `geom.blood` | Zero-alloc predicates (`orient`, `segments_intersect`, `contour_area2`, `contour_is_ccw`, `point_winding_number`, `point_in_contour`), exact `cross_point`, adaptive `SnapRadius` |
| `split.blood` | Contour edge decomposition, collinear/overlap merging, list & spatial Y-bucket sweep intersection splitting |
| `sweep_tree.blood` | Cache-local `ScanList` + array-backed AVL tree with min-heap `b.x` expiration (`SweepTree`) |
| `fill.blood` | Winding-number sweep propagation, `apply_fill_rule`, `apply_overlay_rule`, `overlay_rule_is_fill_top` |
| `extract.blood` | Flat CSR `OverlayGraph`, sharpest-turn `NearestVec` contour walking, cyclic collinear pruning |
| `bind.blood` | O((N + H) log N) sweep-line hole-to-outer-shape binder (`bind_holes`) |
| `overlay.blood` | `Overlay`, `overlay`, `overlay_contours`, `simplify*`, `FloatPointAdapter`, `FloatOverlay`, `float_overlay` |

## Feature Parity vs Upstream `i_overlay 9.5.0`

| Feature | Status | Notes |
|---|---|---|
| Exact integer boolean operations (`i32`) | Supported | All 7 `OverlayRule`s × all 4 `FillRule`s |
| Exact 128-bit predicates & snap-rounding | Supported | Zero overflow across full `i32` coordinates |
| Reusable `OverlayGraph` multi-rule extraction | Supported | Single split + fill sweep, multi-rule extract |
| Self-intersection `simplify` | Supported | Contours, contour slices, shapes, custom options |
| Hole classification & sweep-line nesting | Supported | Multi-level islands, concave shapes, touching vertices |
| Output options (`output_direction`, collinear, `min_output_area`) | Supported | Default CCW outer / CW holes |
| `FloatOverlay` (`f64` scaling adapter) | Supported | Power-of-two exact scaling + custom fixed scale |
| Polyline string clip/slice, stroke/outline, OGC split-pinch mode | Out of scope (v0.1.0) | Focused on polygon boolean & simplify core |

## Verification

```sh
blood check
blood lint
blood test --engine vm
blood test --engine native
```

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

## License & Credits

Licensed under the MIT License (see [LICENSE](LICENSE)). Independent clean-room Blood port inspired by [`iShape-Rust/iOverlay`](https://github.com/iShape-Rust/iOverlay) (`i_overlay 9.5.0`, MIT OR Apache-2.0, by Nail Sharipov). See [NOTICE.md](NOTICE.md).
