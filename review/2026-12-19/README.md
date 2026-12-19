# OpenFrame 3F review candidate — 19 December 2026

**Review only — not for manufacture, ordering or release.** This branch is for Stan's review. It is not merged to main. The reviewer-kit carbon pieces are a last-generation reference, not proof of the current production configuration.

## Source

Onshape workspace: OpenDrone / 3F CAD cleanup, derived from OpenFrame-3F rev2.3. The named snapshot is “3F review candidate 2026-12-19”. The positioned OpenDrone-3 assembly, 3F frame Part Studio, review drawing and separate candidate BOM are in that snapshot. PCB grouping assemblies under Drafts and validation are experiments, not the final positioned assembly.

## What changed

Bumpr Move face 9/10 and TopBumpr Move face 7/8 are unvalidated 27.5 mm hole-spacing trials. Selected bore edges measure 27.5 mm after the edits, versus 26.5 mm before. Selected projected hole centers in the unmated candidate arrangement agree with the carbon holes at displayed precision. This is not a complete profile, tolerance, interference or physical-fit validation. The carbon geometry was preserved. Sketch 45 remains unsolved upstream of Bumpr.

Assembly and tab organization was cleaned up without intentionally moving or replacing the positioned instances. Existing reference and mate errors still need review. The 3F drawing is marked REVIEW - NOT FOR MANUFACTURE; its references, annotations, dimensions and manufacturing suitability are not fully audited.

## Before production

Validate the bumper trials by inspecting complete profiles and testing actual printed parts, fasteners and fit against current carbon. Preserve camera TPU clearance and vibration-isolation function. Check the remaining references and mates, drawing annotations and supplier-ready manufacturing details.

Reconcile the modeled M2x18 hardware with the 12 December M2x20 stack-screw request, including identity, engagement and fit. The 25 October rev2.2 sample instructions specified M2-2.9 proud and M3-0 flush inserts; those historical instructions are not proof of the current CAD or final supplier decision. Verify seats, clearance, tolerances and samples with the supplier.

Confirm the actual boxed TPU set, hardware and spares, straps, pads and build card. The lightweight modeled-candidate BOM is unmated and incomplete; it is not the final kit BOM. Reference electronics are not automatically kit contents. The inherited repository BOM and earlier issue claims require reconciliation against CAD, supplier decisions and physical checks.

Exploratory A1 mini TPU slices were made for selected parts, including both bumper trials. A successful slice is not a physical print, adhesion, strength, vibration or fit pass, and the supplier's process and material grade remain to be chosen.

## Review and release

Review the Onshape branch, drawing and exports together; resolve the gates above before ordering or manufacturing. Stan will validate and merge after review. No release is implied by this folder.
