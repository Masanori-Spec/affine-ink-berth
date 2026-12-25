# AffineInkBerth

[配布ZIPをダウンロード](./AffineInkBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

### Flatten affine-transformed SVG strokes while retaining editable centerlines

Nonuniform scale or shear can distort an ordinary stroke into a quadrilateral that a scalar stroke width cannot reproduce. Non-scaling-stroke (VE) uses its host viewport width; a filled polygon can be correct at one viewport and wrong at another. AffineInkBerth computes exact finite-decimal geometry for independent straight segments, chooses the most editable centerline paths under a width-style cap, and validates actual Inkscape/librsvg rendering before release.

## Offline use
Python 3.10+, NumPy, Pillow, local Inkscape, librsvg, Cairo/GObject shared libraries. Tested Linux Inkscape 1.4 and librsvg 2.60.0. ReportLab only for regenerating the overview PDF. No external media, network, account or paid dependency.

    python3 native.py examples/main/manifest.json my-result
    python3 native.py examples/fixed-ve/manifest.json fixed-viewport-result
    python3 native.py examples/ve-multi-blocked/manifest.json held-result
    python3 native.py examples/main/manifest.json bound-result --source examples/main/result/source.svg

Existing source SVG accepted only if exact bytes match canonical generation from manifest. Not an arbitrary SVG parser. Source unchanged; fresh destination only. Math HOLD gives source.svg and plan.json. Native HOLD retains source, plan, receipt and diagnostic PNGs, removes candidate.svg. Invalid input or execution failure leaves no completed folder. Only verified.svg is released.

## Manifest
    {"width":240,"height":180,"scales":[1,2],"max_width_styles":2,
     "lines":[{"id":"Deck","p":["0","0"],"q":["48","0"],
     "matrix":["2","0","0","1","20","25"],"width":"8",
     "cap":"butt","effect":"none","color":"#246B73","opacity":"1",
     "policy":"keep-line"}]}

Viewport dimensions 32..512 integer, viewBox identical; scales [1] or [1,2]. Width-style cap 0..32. 1..32 lines, distinct ASCII letter-start ID ≤24 letters/digits/underscore. p/q distinct decimal-string points -1000..1000. Nonsingular matrix [a,b,c,d,e,f], linear coefficients -8..8, translations -1000..1000. Width 0.1..64, opacity 0..1, six-digit hex RGB, butt/square cap, effect none/non-scaling-stroke, policy either/keep-line/fill-only. Numeric strings max 6 fractional places. Independent M/L paths only: no dashes, joins, zero-length segments, markers, paint servers, masks, filters, extra transformations or external references. Preserve paint order, RGB and opacity, including overlapping strokes.

## Exact geometry and optimization
Write u=q-p, n=perpendicular(u), A affine linear part. Ordinary stroke transformed tangent A*u and normal A*n. Butt caps can remain scalar-width centerline if these are perpendicular and w×sqrt(|A*n|²/|u|²) is exact finite decimal. Square caps additionally require equal vector lengths. Otherwise compute local rectangular stroke outline with normal offset n*w/(2|u|), tangent extension ±u*w/(2|u|) for square, and transform four vertices. Filled outline must have exact finite decimal coordinates within 10 places; no rounding irrational roots. Similarity can retain an irrational-direction line without forcing irrational polygon vertices.
For VE, transform centerline and retain original width/effect. Fill allowed only declared [1]: calculate polygon in fixed host viewport. **Do not resize a fixed-1x VE fill as if it still had non-scaling-stroke.** For [1,2] VE must remain VE or HOLD.
Width style key = (effect, numeric width). Ordinary and VE widths separate. Any line with no feasible fill requires its editable key. Forced keys must fit cap; rank other line groups by number of editable lines descending, then key order. Objective most editable lines, fewest used styles, lexicographically earliest selected keys. Fill-only never consumes a key. Output has no transforms: editable M/L paths or exact four-point filled polygons. Independent oracle uses determinant area, Cramer's rule boundary intersections, local dot/cross half-plane tests and full binary assignments.

## Native gate
Both real Inkscape and librsvg render source/candidate at every declared scale. Check expected pixel size, alpha and integer black/white composites of RGBA; max per-channel delta ≤1 accepted, any more holds entire candidate. Raw RGBA max reported separately. Different renderers may share raster machinery. Exact geometry can have antialiasing differences; no promise about other zooms, print pipelines, color profiles, editors or general SVG. Fixed-view VE fill flagged in plan. No search for alternative math plans after native rejection.

## Results
Fixed 9 cases: five approved, four math HOLD. Main 7 paths →4 editable/3 fills; pool limited 2/3; fixed VE 0/2; overlap 0/3; square rotation 1/1. Width cap, locked shear, irrational polygon and multi-scale fill-only VE hold.
20 added calibrations: 29 total, 10 verified / 13 math HOLD / 6 native HOLD. Approved 13 editable + 17 filled lines, 4,216,800 pixel pairs ZERO alpha/composite differences. Six holds total 480 out-of-tolerance pixels; max 17. calibration_19 passes 1x tolerance but fails 2x. Representative two diagnostics packaged. Scalarizing a shear changes 48 pixels beyond tolerance. Reusing fixed 1x VE fill at 2x changes 6,906 beyond tolerance; both apps show mismatch. Canonical source replay matched; changed source and existing output refused.
Independent oracle 449 cases (213 candidates/236 holds), 9,642 full assignments, 468 valid and 44,988 half-plane membership checks (22,337 inside); all optima and exact geometry agree.

Different from StrokeHarbor/MiterSill (joins), DashConfluence (dash phase), FocalApex/GradientFrame (gradient coordinates), PatternMoor (pattern), ViewboxDock (viewport) and InkVectorDock (stroke thickness). This is an affine single-segment stroke/fill representation and width-style roster authoring workflow.

    bash tests/verify_release.sh /path/to/new-verification-folder

MIT, English/Japanese READMEs, primary references, PDF and synthetic examples. No external artwork, general SVG converter or invention claim.
