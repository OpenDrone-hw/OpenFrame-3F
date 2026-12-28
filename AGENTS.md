# OpenFrame-3F

The 3" frame. The design source is the Onshape document in
`cad/onshape.json` (OpenDrone-V2, workspace 3"); this repository holds
the link, the released exports and the parts lists. Use the Onshape skill for any CAD work.

| | |
|---|---|
| License | CERN-OHL-S-2.0 |

- `images/` is generated, never edited by hand.
- Never edit a file under `releases/`. Fix the model in Onshape and release a new revision.
- A part added, removed or re-counted in the Onshape assembly changes `bom.csv` in the same pull request.
- The 3" and 5" frames share one Part Studio in OpenDrone-V2; a change to a shared part affects both repositories.
- Contribution process: [CONTRIBUTING.md](CONTRIBUTING.md).
