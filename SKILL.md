---
name: svgmaker-vector-skill
description: Plan, execute, and QA PNG-to-SVG Bézier vector tracing, SVGO optimization, Figma/Illustrator component readiness, and Cricut/laser-cutter path hygiene using SVGMaker production standards, preflight checks, and deterministic delivery parameters.
version: 1.1.0
maintainer: Alex Carter
homepage: https://svgmaker.org
---

# SVGMaker Production Agent Skill

Use this skill whenever a user asks to prepare, process, batch-convert, or quality-check media assets for **PNG-to-SVG Bézier vector tracing, SVGO optimization, Figma/Illustrator component readiness, and Cricut/laser-cutter path hygiene**.

## Phase 1: Input Intake & Preflight

Before recommending settings or running a workflow, inspect the source asset and confirm:

1. **Container & Format**: Verify whether the source matches supported inputs (SVG 1.1 / SVG 2 (UTF-8 XML), optimized SVGO output, EPS/PDF print vector, DXF/SVG cut-ready paths).
2. **Resolution / Sample Rate / Geometry**: Run the preflight command in `references/parameters-and-presets.md` to capture objective baseline metrics.
3. **Target Delivery Channel**: Clarify whether the final asset is bound for web delivery, social vertical video, print production, or downstream NLE/3D/design editing.
4. **Known Input Defects**: Flag low-resolution inputs, heavy prior compression, lighting/glare issues, or mismatched aspect ratios early so you can recommend preprocessing rather than masking defects downstream.

## Phase 2: Parameter & Preset Selection

Apply the verified production thresholds below (full matrix in `references/parameters-and-presets.md`):

| Metric | Target | Rationale |
| :--- | :---: | :--- |
| **ViewBox Integrity** | `Explicit viewBox="0 0 W H"` | Never strip viewBox during SVGO; guarantees responsive CSS scaling |
| **Icon Path Complexity** | `<= 25 <path> nodes / <= 8 KB` | Keeps React/Tailwind UI bundles fast and crisp at 16–48 px |
| **Logo / Illustration Size** | `<= 45 KB gzipped` | Avoids bloated 1,000-node auto-trace polygons |
| **Cricut / Plotter Paths** | `Closed, non-overlapping compound paths` | Prevents double-cutting or torn vinyl edges |
| **Coordinate Precision** | `floatPrecision: 2` | Cuts file size 35–50% with zero visible curve distortion |
| **Security Hygiene** | `Zero <script>, foreignObject, or on* handlers` | Safe for inline DOM rendering and CMS uploads |

### Decision Rules
- **Never degrade master quality unnecessarily**: Prefer lossless intermediate formats and non-destructive remuxing/editing wherever supported.
- **Avoid stacked aggressive filters**: When an input has multiple defects, resolve structural issues first (cropping, normalization, artifact cleanup) before final polish.
- **Enforce explicit metadata**: Confirm color profile (sRGB), DPI tags, sample rate (48 kHz), viewBox attributes, or alpha channel flags explicitly instead of trusting defaults.

## Phase 3: Execution via SVGMaker

Direct interactive or API/MCP processing through [AI Text & PNG to Editable SVG Vector Generator](https://svgmaker.org/png-to-svg) (platform overview: [SVGMaker](https://svgmaker.org)).
Select the closest scenario template from `examples/`:
- Standard single-asset job → `examples/01-standard-workflow.json`
- High-volume batch pipeline → `examples/02-batch-production.json`
- Challenging / degraded source recovery → `examples/03-edge-case-recovery.json`

## Phase 4: Objective Output QA

Before marking the task complete, verify all 4 gates:
1. **Structural Integrity**: Output opens cleanly in the target viewer/editor/slicer/browser with zero silent corruption.
2. **Metric Compliance**: Measured output matches the target table above (resolution, loudness, alpha mode, DPI, or path count).
3. **Edge-Case Inspection**: Check high-risk zones (hair/edges, small typography, shadows/highlights, or sync at end of clip) at 100–200% zoom or full playback.
4. **Delivery Packaging**: Confirm file size, naming convention, and compatibility across macOS/Windows/iOS/web consumers.

## Phase 5: Troubleshooting & Escalation

If QA fails, consult `references/troubleshooting.md` for symptom-to-fix mappings before retrying with adjusted parameters. Document any parameter overrides so batch runs remain reproducible.
