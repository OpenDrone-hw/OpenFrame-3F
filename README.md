# OpenFrame-3F

OpenDrone's 3" carbon fibre frame for freestyle flying. [See the 5" frame](https://github.com/OpenDrone-hw/OpenFrame-5F).

| Assembled | Exploded |
|:---:|:---:|
| <img src="images/assembly.png" width="100%" alt="OpenFrame-3F assembled, frame and hardware only, render" /> | <img src="images/exploded.png" width="100%" alt="OpenFrame-3F exploded view, render" /> |

[![Status](https://img.shields.io/endpoint?url=https://opendrone.be/api/status/OpenFrame-3F.json)](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#the-life-of-a-project)

[CNC parts](releases/rev2.2/step/), [TPU prints](print/rev2.3/), [A1 mini plate](print/rev2.3/OpenFrame-3F-rev2.3-TPU-A1mini.3mf)

The aluminium camera side plates are anodised gold (Pantone 7549 C).
Incutec prints the TPU parts in black and PCB green.

## At a glance

| | |
|---|---|
| Wheelbase | 141 mm |
| Props | 3" |
| Top / middle / bottom plate | 2.0 / 2.5 / 2.5 mm carbon |
| Arms, cross | 4 mm carbon |
| Carbon | T700 / epoxy, 3K twill outer layers, matte both faces (rev2.2 machining specification) |
| Camera side plates | 6 mm CNC aluminium |
| Stack mount | 20 x 20 M2 (self-clinching nuts), 25.5 x 25.5 (Ø2.1 through) |
| Motor mount | Four M2 slots for 9 mm and 12 mm bolt circles |
| Standoffs | 20 mm, M3 female-female, OD 5 |
| Weight | 80 g measured: carbon, aluminium and hardware, without the TPU parts |

## Revisions

| Rev | Date | Used for | Files |
|---|---|---|---|
| rev1 | 2026-07-05 | first CNC samples | [`releases/rev1`](releases/rev1) |
| rev2 | 2026-10-20 | handoff package rev F | [`releases/rev2`](releases/rev2) |
| rev2.1 | 2026-10-21 | handoff package rev G, not exported | named Onshape version only |
| rev2.2 | 2026-10-24 | machined parts | [`releases/rev2.2`](releases/rev2.2) |
| rev2.3 | 2026-12-12 | TPU parts with the rev2.2 machined geometry | [`releases/rev2.3`](releases/rev2.3) |

Use the [rev2.2 Part Studio](https://cad.onshape.com/documents/78e093d02798373a79bc68d0/v/dd9b3795b948f799ff588934/e/706f33d195388d882b65aa32) for machined parts and the [rev2.3 Part Studio](https://cad.onshape.com/documents/78e093d02798373a79bc68d0/v/9c48d04c366c9337691e7d5e/e/706f33d195388d882b65aa32) for TPU parts.

See the [changelog](CHANGELOG.md) for design changes. Each export folder includes a manifest with the source version and file checksums.

| | |
|---|---|
| Editable workspace | [OpenDrone-V2, 3"](https://cad.onshape.com/documents/78e093d02798373a79bc68d0/w/0fcddf153f58a0417231386c) |
| Link file | [`cad/onshape.json`](cad/onshape.json): document, workspace, element and part ids |
| Bill of materials | [`bom.csv`](bom.csv): assembly counts and kit sizes |
| Standard | Incutec mechanical repository template |

## What is in a set

These tables follow the rev2.2 assembly. The [rev2.3 prints](#printing-the-tpu-parts) use TPU even where the model says PLA.

```mermaid
flowchart TB
  SET["OpenFrame-3F set"] --> CF["CNC carbon"]
  SET --> AL["CNC aluminium side plates"]
  SET --> TPU["TPU parts"]
  SET --> KIT["Hardware"]
  SET --> PAD["Anti-slip pad"]
```

**CNC carbon**

| Part | Type | Qty | Thickness |
|---|---|---|---|
| Arm | arm | 4 | 4 mm |
| Base-Bot | plate | 1 | 2.5 mm |
| Base-Top | plate | 1 | 2.5 mm |
| Cross | cross | 1 | 4 mm |
| Top | plate | 1 | 2 mm |

**CNC aluminium**

| Part | Type | Qty | Thickness |
|---|---|---|---|
| Standoff-L | camera side plate | 1 | 6 mm |
| Standoff-R | camera side plate | 1 | 6 mm |

**Bought**

| Part | Type | Qty | Thickness |
|---|---|---|---|
| Standoff M3 F-F 20 OD5 | standoff | 4 |  |

**Anti-slip pad**

Use a 73.1 x 15.5 x 3.0 mm strip of black silicone, 30 to 40 Shore A, with 3M adhesive backing (rev C). The [rev2.2 pad](releases/rev2.2/step/anti-slip-pad.step) measures 77.1 x 15.5 x 2.5 mm.

**3D printed TPU**

| Part | Type | Qty | Thickness |
|---|---|---|---|
| Airtag/Antenna-Mount | mount | 1 |  |
| bootFL | arm boot | 1 |  |
| bootFR | arm boot | 1 |  |
| bootRL | arm boot | 1 |  |
| bootRR | arm boot | 1 |  |
| Bumpr | bumper | 1 |  |
| Cam-Mount-L | camera soft mount | 1 |  |
| Cam-Mount-R | camera soft mount | 1 |  |
| VTX-Mount | air unit mount | 1 |  |
| xt30Mount | XT30 mount | 1 |  |

Self-clinching nuts (304 stainless, 7 x M3-0 + 4 x M2-2.9) are pressed into the
middle plate by the carbon supplier. The M3-0 nuts sit flush in a Ø6.7 x 1.55
seat; the M2-2.9 nuts have no seat and their head stands 1.5 mm proud of the top face.

## Printing the TPU parts

The [A1 mini plate](print/rev2.3/OpenFrame-3F-rev2.3-TPU-A1mini.3mf) holds 10 parts for one frame, including the double VTX mount.
Print in TPU 95A. The [individual STLs](print/rev2.3/) include a single VTX mount as an alternative.
Both sizes share the VTX files. Use the camera mounts for your frame size.
If you have the earlier rev1 carbon plates, check the mounting points before printing replacements.

## Hardware bag

One bag per frame: every screw and nut kind of the frame plus 2 spares
(49 screws in 7 kinds). Every screw is black-oxide alloy steel, class 12.9.
The bumper holes get an M3x6 without the bumper and an M3x8 with it; both ship.

| IPN | Item | Nylon patch | In the frame | In the bag | Where |
|---|---|---|---|---|---|
| `FAS-M3X9-BH-NP` | ISO 7380-1 M3x9 | yes | 5 | 7 | arms + cross, no washer |
| `FAS-M3X6-BH-NP` | ISO 7380-1 M3x6 | yes | 14 | 16 | camera side plates, standoff ends, XT30 mount |
| `FAS-M3X8-BH-NP` | ISO 7380-1 M3x8 | yes | 4 | 6 | AirTag/antenna mount, bumper option |
| `FAS-M3X8-CSK` | ISO 10642 M3x8 | no | 2 | 4 | front standoff bottoms |
| `FAS-M2X20-SHCS` | ISO 4762 M2x20 | no | 4 | 6 | stack |
| `FAS-M2X10-BH` | M2x10 button head | no | 2 | 4 | camera pivots |
| `FAS-M2X5-CSK` | ISO 10642 M2x5 | no | 4 | 6 | air unit |
| `FAS-NUT-M2-NYL` | ISO 10511 thin nylon lock nut M2 |  | 4 | 6 | stack |
| `FRM-SO-3-20` | standoff M3 F-F 20 mm OD 5, aluminium |  | 4 | 4 |  |

Motor screws and prop screws ship with the motors and are not frame hardware; the assembly models 8 extra M2x10 in the prop positions only as placeholders. The stack grommets ship with the boards, not in this bag.

Hardware per set as counted in the Onshape assembly ([`bom.csv`](bom.csv), kind `hardware`):

| Item | Standard | Size | Qty |
|---|---|---|---|
| Socket button head screw M3x0.5 x 10 | ISO 7380-1 | M3x10 | 5 |
| Socket button head screw M3x0.5 x 6 | ISO 7380-1 | M3x6 | 14 |
| Socket button head screw M3x0.5 x 8 | ISO 7380-1 | M3x8 | 4 |
| Hex socket countersunk head screw M3x0.5 x 8 | ISO 10642 | M3x8 | 2 |
| Hex socket head cap screw M2x0.40 x 18 | ISO 4762 | M2x18 | 4 |
| Prevailing torque nut thin M2x0.40 | ISO 10511 | M2 | 4 |
| Socket button head screw M2x0.4 x 10 | ISO 7380 (Onshape library; ISO 7380-1 starts at M3) | M2x10 | 10 |
| Hex socket countersunk head screw M2x0.4 x 5 | ISO 10642 | M2x5 | 4 |
| m2 pressnut | self-clinching nut M2-2.9, 304 stainless | M2 | 4 |
| m3 pressnut | self-clinching nut M3-0, 304 stainless | M3 | 7 |
| Grommet M2 |  | M2 | 8 |
| Washer M3 |  | M3 | 5 |

The kit differs from the model in three places: M3x9 without a washer on the arms and cross (the model has M3x10 on a washer), M2x20 on the stack (the model has M2x18), and no grommets (they ship with the boards).

## Checks on rev2.2

The October [fit checks](CHANGELOG.md#rev22) refer to the rev2.2 model.

| Check | Result |
|---|---|
| Screws into nuts | arm and cross M3x9 without a washer pass bottom plate 2.5 + arm or cross 4.0 + middle plate 2.5 = 9.0 mm: the nominal tip ends at the top face of the middle plate, at the M3-0 nut head (head 0.05 mm proud to 0.20 mm below the top face). The ESC clearance was checked on 2026-10-24 for M3x10 against the provisional 2.4 mm insert model only; check it on the assembled sample |
| Side plate screws | 3.5 to 4.5 mm of thread |
| Stack | M2x20 with a thin nylon lock nut (the model has M2x18) |
| Duplicates | none (the bumper M3x6 / M3x8 pair is the deliberate option) |

## Key dimensions

These dimensions follow the rev2.2 machining specification; where it differs from the [Onshape drawing](releases/rev2.2/drawings/Drawing-1.pdf), the specification governs. The drawing shows earlier hole tolerances, camera plate drill depths and Ø3.5 / Ø4.5 press-nut holes; the specification and STEP give Ø4.22 for both.
Use the [left](releases/rev2.2/step/Standoff-L.step) and [right](releases/rev2.2/step/Standoff-R.step) STEP files. The M3 tap drill depths are 4.61 and 5.0 mm at the top and 5.0 mm at the bottom.

| | |
|---|---|
| M3 bolt holes | Ø3.00 to 3.10 (+0.10/0): as tight as possible for a standard bolt, never below the bolt diameter. The Onshape drawing says H8 (3.000-3.010) |
| M2 bolt holes | Ø2.1 |
| Nut holes, middle plate | M3-0: Ø4.22 +0.08/0, seat Ø6.7 +0.10/0 x 1.55 +0.05/0 deep, head flush. M2-2.9: Ø4.22 +0.08/0, no seat, head 1.5 mm proud. Pressed in from the top face (the side without the countersinks) |
| Countersinks, middle plate | Ø3 + 1.8 mm 45° (M3 countersunk) |
| Bolt-head counterbore, bottom plate | Ø4.1 (M2 button head) |

Chamfers 0.5 mm 45°, outer fillets R1.0 mm, inner fillets R1.05 mm unless the
drawing says otherwise. The cross-to-arm fit is a press fit with no visible play:
the mating edges are machined to the CAD (gap 0.025 mm arm to cross, 0.05 mm arm to arm)
and the production fit is agreed on the samples (spec 4.2). The Onshape drawing
gives 0.000-0.100 mm.

## Licence

Hardware licensed under [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt),
see [LICENSE](LICENSE). Contributing: [CONTRIBUTING.md](CONTRIBUTING.md).
