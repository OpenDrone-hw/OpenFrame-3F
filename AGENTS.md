# OpenFrame-3F

The 3" frame. The design source is the Onshape document in
`cad/onshape.json` (OpenDrone-V2, workspace 3"); this repository holds
the link, the released exports and the parts lists. It follows the Incutec
mechanical repository template. Use the Onshape skill for any CAD work.

Incutec team agents: read `~/Incutec/AGENTS.md` (or `$INCUTEC_WORKSPACE/AGENTS.md`) first.

| | |
|---|---|
| Status | See the `status-*` topic on the repo. Never written here. |
| Validate | `python3 <hardware-tooling>/hardware/mechanical_check.py .` |
| Release | `onshape_release.py cad/onshape.json --version <rev> --apply`, then one commit adding `releases/<rev>/` |
| License | CERN-OHL-S-2.0 |

- `images/` is generated, never edited by hand: `python3 <hardware-tooling>/hardware/frame_render/render.py . --step <assembly.step>` from the profile `cad/render.json` (the same images are the GitHub README and the shop product shots; `--shop <dir>` writes those).
- Never edit a file under `releases/`. Fix the model in Onshape and release a new revision.
- A part added, removed or re-counted in the Onshape assembly changes `bom.csv` in the same pull request.
- The 3" and 5" frames share one Part Studio in OpenDrone-V2; a change to a shared part affects both repositories.
- Sourcing (suppliers, prices, quotes, RFQs, contacts) is handled by Incutec and never lives in OpenDrone repositories.
- Contribution process: [CONTRIBUTING.md](CONTRIBUTING.md).
