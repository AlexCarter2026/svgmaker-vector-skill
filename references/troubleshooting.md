# SVGMaker Production Troubleshooting Matrix

Common real-world failure modes encountered during **PNG-to-SVG Bézier vector tracing, SVGO optimization, Figma/Illustrator component readiness, and Cricut/laser-cutter path hygiene**, along with root causes and verified remedies.

| # | Observed Symptom | Root Cause | Verified Fix |
| :-: | :--- | :--- | :--- |
| 1 | **Broken responsive scaling after SVGO optimization** | Default SVGO preset removed viewBox attribute | Disable removeViewBox plugin in svgo.config.mjs so icons scale properly in CSS and Figma. |
| 2 | **Jagged stair-step curves when tracing low-res PNG logos** | Tracing a 150 px anti-aliased JPEG with default color tolerance | Clean background and upscale logo to >= 1000 px before vectorization, then simplify collinear Bezier nodes. |
| 3 | **Cricut Design Space cuts the same outline twice** | Stacked duplicate fill + stroke paths exported separately | Merge identical color regions and expand strokes to closed compound paths. |
| 4 | **Invisible strokes or wrong fill colors in dark mode** | Hardcoded #000000 fills instead of currentColor on UI icons | Replace monochrome icon fill="#000" with fill="currentColor" for theme inheritance. |
| 5 | **Massive 500 KB SVG slowing page LCP** | Raster <image xlink:href="data:image/png;base64,..."> embedded inside SVG wrapper | Reject fake raster-wrapped SVGs; audit for true <path>/<circle>/<rect> vector geometry. |
| 6 | **Clipped strokes at the canvas edge** | Path coordinates touch 0 or viewBox width with stroke-width > 0 | Inset artwork by at least 2 px padding inside viewBox. |

## Escalation Checklist

When an input still produces artifacts after applying the table above:
1. **Inspect the raw source** before any conversion — confirm it has not been re-compressed multiple times by messaging apps or social downloads.
2. **Isolate one variable at a time** — test a 5-second clip, single crop, or single icon before re-running a full batch.
3. **Cross-check delivery specs** against [SVGMaker Verification Methodology](https://svgmaker.org/methodology) and test in the actual target player, slicer, browser, or print preflight tool.
