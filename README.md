# OpenFrame-3F

The 3" OpenFrame: a CNC carbon fibre freestyle FPV frame in the
incutec OpenDrone line. The 3" and 5" frames are separate repositories:
[OpenFrame-3F](https://github.com/OpenDrone-hw/OpenFrame-3F) and
[OpenFrame-5F](https://github.com/OpenDrone-hw/OpenFrame-5F).

| Assembled | Exploded |
|:---:|:---:|
| <img src="images/assembly.png" width="100%" alt="OpenFrame-3F assembled, frame and hardware only, render" /> | <img src="images/exploded.png" width="100%" alt="OpenFrame-3F exploded view, render" /> |

[![Status](https://img.shields.io/endpoint?url=https://opendrone.be/api/status/OpenFrame-3F.json)](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#the-life-of-a-project)

The CNC carbon parts, the CNC aluminium camera side plates and the bought
hardware are final in rev2.2. The printed TPU parts are
printed by Incutec in black and PCB green. The aluminium camera side plates
are anodised Pantone 7549 C (gold).

## At a glance

| | |
|---|---|
| Wheelbase | 141 mm |
| Props | 3" |
| Top / middle / bottom plate | 2.0 / 2.5 / 2.5 mm carbon |
| Arms, cross | 4 mm carbon |
| Camera side plates | 6 mm CNC aluminium |
| Stack mount | 20 x 20 M2 (self-clinching nuts), 25.5 x 25.5 (Ø2.1 through) |
| Motor mount | 9 x 9 and 12 x 12, M2 |
| Standoffs | 20 mm, M3 female-female, OD 5 |
| Weight | 80 g measured: carbon, aluminium and hardware, without the TPU parts |

## Revisions

```mermaid
flowchart LR
  R0["rev1<br/>2026-07-05<br/>first CNC samples, the only produced revision"] --> R1
  R1["rev2<br/>2026-10-20<br/>handoff package rev F"] --> R2
  R2["rev2.1<br/>2026-10-21<br/>handoff package rev G, not exported"] --> R3
  R3["rev2.2<br/>2026-10-24<br/>final CNC parts and hardware"] --> R4
  R4["rev2.3<br/>2026-12-12<br/>TPU parts as printed for the reviewer kits"]
```

| Rev | Date | Used for | Files |
|---|---|---|---|
| rev1 | 2026-07-05 | first CNC samples, the only produced revision | [`releases/rev1`](releases/rev1) |
| rev2 | 2026-10-20 | handoff package rev F | [`releases/rev2`](releases/rev2) |
| rev2.1 | 2026-10-21 | handoff package rev G, not exported | named Onshape version only |
| rev2.2 | 2026-10-24 | final CNC parts and hardware | [`releases/rev2.2`](releases/rev2.2) |
| rev2.3 | 2026-12-12 | TPU parts as printed for the reviewer kits; CNC and bought parts unchanged | [`releases/rev2.3`](releases/rev2.3) |

Every revision is a named version in the Onshape document OpenDrone-V2, exported
once to `releases/<rev>/` (STEP per part, drawing PDF, `manifest.json` with
SHA-256 per file) and never edited. rev2.2 is the Onshape version
`standardised and fixed` of the branch `3in-fixes`. Changes per revision:
[`CHANGELOG.md`](CHANGELOG.md).

| | |
|---|---|
| Source | [Onshape document OpenDrone-V2](https://cad.onshape.com/documents/78e093d02798373a79bc68d0/w/0fcddf153f58a0417231386c) |
| Link file | [`cad/onshape.json`](cad/onshape.json): document, workspace, element and part ids |
| Bill of materials | [`bom.csv`](bom.csv): every part and every piece of hardware in a set, counted from the assembly |
| Standard | Incutec mechanical repository template |

## What is in a set

From [`bom.csv`](bom.csv) (rev2.2). Materials are as set in the Onshape
model and blank where the model sets none (printed parts are marked PLA in the
model and printed in TPU); the process column is not from the model.

```mermaid
flowchart TB
  SET["OpenFrame-3F set"] --> CF["CNC carbon"]
  SET --> AL["CNC aluminium side plates"]
  SET --> TPU["TPU parts"]
  SET --> KIT["Hardware bag"]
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

**Moulded**

| Part | Type | Qty | Thickness |
|---|---|---|---|
| anti-slip pad | pad | 1 |  |

The released pad export (`releases/rev2.2/step/anti-slip-pad.step`) predates the current pad, rev C (founder decision 2026-12-02, 3" length 2026-12-12): 15.5 x 73.1 x 3.0 mm, cut from black silicone sheet, 30 to 40 Shore A, 3M adhesive back, no logo; the 3" pad is 15.5 x 73.1 mm, the 5" pad 15.5 x 93.1 mm. Rev C replaces the compression-moulded rev B (2.0 mm, debossed logo). The export is 15.5 x 77.1 x 2.5 mm (Onshape part `RIDD`).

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

STL per printed part in [`print/rev2.3/`](print/rev2.3/), from the rev2.3 model, plus a Bambu Studio plate for the A1 mini with the kit set. Print in TPU 95A. The VTX and camera mounts fit both frames.

## Hardware bag

<img src="images/kit.png" width="860" alt="OpenFrame-3F hardware laid out, render: letters are frame and printed parts, numbers the hardware bag" />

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

Run on the STEP export of rev2.2 on 2026-10-24: thread engagement and clearance
for every screw, and a geometry comparison of every CNC part with the previous
revision (see [`CHANGELOG.md`](CHANGELOG.md)).

| Check | Result |
|---|---|
| Screws into nuts | arm and cross M3x9 without a washer pass bottom plate 2.5 + arm or cross 4.0 + middle plate 2.5 = 9.0 mm: the nominal tip ends at the top face of the middle plate, at the M3-0 nut head (head 0.05 mm proud to 0.20 mm below the top face). The ESC clearance was checked on 2026-10-24 for M3x10 against the provisional 2.4 mm insert model only; check it on the assembled sample |
| Side plate screws | 3.5 to 4.5 mm of thread |
| Stack | M2x20 with a thin nylon lock nut (the model has M2x18) |
| Duplicates | none (the bumper M3x6 / M3x8 pair is the deliberate option) |

## Key dimensions

From the drawing in Onshape and the rev2.2 frame parts specification (handoff package rev2.2, sent to the suppliers 2026-10-25). Where they differ, the specification governs.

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
