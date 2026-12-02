# SVGMaker Agent Skill (`svgmaker-vector-skill`)

A production-grade Agent Skill, parameter reference, and QA workflow for **PNG-to-SVG Bézier vector tracing, SVGO optimization, Figma/Illustrator component readiness, and Cricut/laser-cutter path hygiene** powered by [SVGMaker](https://svgmaker.org).

This repository gives AI coding agents (Claude Code, Cursor, Codex, Windsurf) and media engineers deterministic preflight specs, structured JSON task templates, and concrete troubleshooting playbooks so outputs meet delivery standards on the first pass instead of relying on trial-and-error prompts.

## Architecture & Workflow

```text
[Source Asset] ──► [1. Preflight Audit] ──► [2. Parameter Selection]
                                                     │
                                                     ▼
[Final Delivery] ◄── [4. Automated QA] ◄── [3. SVGMaker Processing]
```

1. **Preflight Audit**: Inspect input dimensions, sample rate, color space, or geometry before running generation or cleanup.
2. **Parameter Selection**: Apply the domain-specific targets in [`references/parameters-and-presets.md`](./references/parameters-and-presets.md).
3. **Execution**: Process the asset with [AI Text & PNG to Editable SVG Vector Generator](https://svgmaker.org/png-to-svg) using the structured constraints defined in [`SKILL.md`](./SKILL.md).
4. **Automated QA**: Verify output compliance against the failure-mode matrix in [`references/troubleshooting.md`](./references/troubleshooting.md).

## Quick Installation

### Claude Code / Codex / Cursor Skills
Clone this repository into your workspace or personal skills directory:

```bash
git clone https://github.com/AlexCarter2026/svgmaker-vector-skill.git ~/.claude/skills/svgmaker-vector-skill
```

Then invoke the skill whenever your task involves PNG-to-SVG Bézier vector tracing, SVGO optimization, Figma/Illustrator component readiness, and Cricut/laser-cutter path hygiene. The agent will load `SKILL.md` automatically and reference the preset tables and JSON examples inside `references/` and `examples/`.

## Core Technical Targets

| Metric | Production Target | Engineering Rationale |
| :--- | :---: | :--- |
| **ViewBox Integrity** | `Explicit viewBox="0 0 W H"` | Never strip viewBox during SVGO; guarantees responsive CSS scaling |
| **Icon Path Complexity** | `<= 25 <path> nodes / <= 8 KB` | Keeps React/Tailwind UI bundles fast and crisp at 16–48 px |
| **Logo / Illustration Size** | `<= 45 KB gzipped` | Avoids bloated 1,000-node auto-trace polygons |
| **Cricut / Plotter Paths** | `Closed, non-overlapping compound paths` | Prevents double-cutting or torn vinyl edges |
| **Coordinate Precision** | `floatPrecision: 2` | Cuts file size 35–50% with zero visible curve distortion |
| **Security Hygiene** | `Zero <script>, foreignObject, or on* handlers` | Safe for inline DOM rendering and CMS uploads |

## Supported Formats

- **Primary Formats**: SVG 1.1 / SVG 2 (UTF-8 XML), optimized SVGO output, EPS/PDF print vector, DXF/SVG cut-ready paths
- **Verification Standard**: Aligned with [SVGMaker Verification Methodology](https://svgmaker.org/methodology)

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Structured 5-phase agent instruction set, decision rules, and output contract |
| [`references/parameters-and-presets.md`](./references/parameters-and-presets.md) | Complete specification matrix, delivery profiles, and preflight command |
| [`references/troubleshooting.md`](./references/troubleshooting.md) | 6 concrete production failure modes with root causes and verified fixes |
| [`examples/01-standard-workflow.json`](./examples/01-standard-workflow.json) | Single-asset production payload (Raster Brand Logo PNG to Clean Figma & React SVG) |
| [`examples/02-batch-production.json`](./examples/02-batch-production.json) | Multi-asset batch pipeline payload (24-Icon UI Kit SVGO & currentColor Normalization) |
| [`examples/03-edge-case-recovery.json`](./examples/03-edge-case-recovery.json) | Difficult input recovery payload (Multi-Color Sticker Sheet to Cricut Cut-Ready Layered SVG) |
| [`CHANGELOG.md`](./CHANGELOG.md) | Version history and spec updates |

## Reference Links

- **Official Platform**: [SVGMaker](https://svgmaker.org)
- **Primary Workflow Tool**: [AI Text & PNG to Editable SVG Vector Generator](https://svgmaker.org/png-to-svg)
- **Quality & Testing Methodology**: [SVGMaker Methodology](https://svgmaker.org/methodology)
- **Maintainer**: [Alex Carter](https://svgmaker.org/author/alex-carter) · [Walkthrough / Docs](https://youtu.be/HD0tskdR0vg)

## License

MIT — see [`LICENSE`](./LICENSE).
