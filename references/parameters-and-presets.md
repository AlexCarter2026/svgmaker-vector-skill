# SVGMaker Parameters, Delivery Profiles & Preflight Reference

This reference documents objective engineering targets for **PNG-to-SVG Bézier vector tracing, SVGO optimization, Figma/Illustrator component readiness, and Cricut/laser-cutter path hygiene** aligned with [SVGMaker Methodology](https://svgmaker.org/methodology).

## 1. Core Specification Table

| Parameter | Target Value | Why It Matters |
| :--- | :---: | :--- |
| **ViewBox Integrity** | `Explicit viewBox="0 0 W H"` | Never strip viewBox during SVGO; guarantees responsive CSS scaling |
| **Icon Path Complexity** | `<= 25 <path> nodes / <= 8 KB` | Keeps React/Tailwind UI bundles fast and crisp at 16–48 px |
| **Logo / Illustration Size** | `<= 45 KB gzipped` | Avoids bloated 1,000-node auto-trace polygons |
| **Cricut / Plotter Paths** | `Closed, non-overlapping compound paths` | Prevents double-cutting or torn vinyl edges |
| **Coordinate Precision** | `floatPrecision: 2` | Cuts file size 35–50% with zero visible curve distortion |
| **Security Hygiene** | `Zero <script>, foreignObject, or on* handlers` | Safe for inline DOM rendering and CMS uploads |

## 2. Preflight Inspection Command

Run this read-only command locally to measure baseline asset properties before processing:

```bash
node -e '
const fs = require("fs");
const s = fs.readFileSync(process.argv[1], "utf8");
const paths = (s.match(/<path\b/g) || []).length;
const hasVB = /viewBox="[^"]+"/.test(s);
const unsafe = /<script|on\w+\s*=|foreignObject/i.test(s);
console.log({ file: process.argv[1], bytes: Buffer.byteLength(s), paths, hasViewBox: hasVB, unsafe });
' "$1"
```

## 3. Recommended Delivery Profiles

### Profile A: Interactive Web & Mobile Delivery
- **Priority**: Fast first-frame load, universal browser compatibility (Chrome, Safari, Firefox, iOS), compact file size.
- **Guidance**: Enforce standard sRGB / `yuv420p` / UTF-8 / `viewBox` invariants and verify output size before publishing.

### Profile B: Studio / Editing Master
- **Priority**: Zero generation loss for downstream work in Figma, Blender, Premiere Pro, DaVinci Resolve, or print labs.
- **Guidance**: Export lossless or high-bit-depth intermediates (SVG 1.1 / SVG 2 (UTF-8 XML)) and defer lossy web compression to the very last pipeline stage.

### Profile C: Automated Batch Pipeline
- **Priority**: Reproducibility across 10–100+ files with deterministic naming and zero manual spot-fixing.
- **Guidance**: Validate every file with a preflight script, log pass/fail metrics to JSON, and quarantine outliers for manual inspection via [SVGMaker](https://svgmaker.org).
