# Changelog

All notable changes to the **Snapmaker SOLIDWORKS CAM Post-Processor** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com), and this project adheres to [Semantic Versioning](https://semver.org).

## v1.1.0

### Added
- **Snapmaker CNC Header Metadata:** Added `;Header Start` / `;header_type: cnc` comment blocks to `START_OF_TAPE` so Snapmaker Luban and the touchscreen controller recognize files as CNC jobs instead of 3D prints.

### Fixed
- **Lead-In / Lead-Out Compensation (`G40`/`G41`/`G42`):** Removed `<G:COMP>` and `<G:40>` tags from `LINE_LEADIN_MOVE_MILL`, `LINE_LEADOUT_MOVE_MILL`, and `RAPID_LEADOUT_MOVE_MILL` to prevent concentric multi-operation toolpaths (e.g., Rough Mill + Contour Mill) from shifting or being ignored by Marlin firmware.
- **Explicit `G0`/`G1` on Lead Moves:** Forced non-modal `G0` and `G1` output on all lead-in and lead-out lines.

---

## v1.0.0

### Added
- **Initial 3-Axis Mill Release:** Compiled post-processor (`Snapmaker_A350.ctl`, `Snapmaker_A350.lng`) and full UPG-2 source files (`Snapmaker_A350.src`, `Snapmaker_A350.LIB`).
- **Marlin-Compatible Start & End Routines:** Configured `G21` (metric), `G90` (absolute), `15 mm` safe Z clearance, `M3 P100` (100% spindle power) with a `G4 S3` spin-up pause, and clean `M5` spindle shutdown.
- **Non-Modal Motion & Incremental Arcs:** Forced explicit `G0`, `G1`, `G2`, and `G3` commands on every motion line using incremental `I`/`J` arc centers (`ARC_CENTER=INCREMENTAL`) for clean rendering in Snapmaker Luban.
- **Hardware Verification:** Tested in SOLIDWORKS 2025 on a Snapmaker 2.0 A350 with the 200W CNC Module.

### Removed
- Stripped unsupported industrial Fanuc commands (`O`-numbers, `G28`, `G43`, `G54`–`G59`, `G80`, `T1 M6`, `M8`/`M9`, and `M30`).
