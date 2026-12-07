# Stackable Storage Box with Snap-Shut Sliding Lid

A 3D-printable storage box with a sliding lid that snaps shut, a label holder on the front, and a self-centering stacking edge. Both parts print without supports.

Designed by **Mark Castelluccio**. The model was built in [SolidCraft](https://solidcraft.io/) by [Claude Code](https://claude.com/claude-code), Anthropic's AI coding agent, which drove SolidCraft through its MCP server from Mark's descriptions and reference photos. The idea came from a [Print N Repeat video](https://www.youtube.com/watch?v=C7cZ_wLDjIs) about designing a stackable box with AI in SolidCraft. This design was modelled independently from photos and contains no files from that project.

## Files

| File | Use |
|---|---|
| `stackable_box.sc` | SolidCraft source: full feature timeline and parameters |
| `stackable_box.3mf` | Ready to print: box and lid laid flat on their print faces |
| `stackable_box.step` | Neutral CAD exchange format |
| `versions/` | Earlier design iterations (v1 to v3) |

## Features

- **Sliding lid, flush with the box top.** The lid's 2 mm edges run in grooves in the side and back walls. Its raised centre sits level with the rim, and its front block fills the front opening flush with the box's front face.
- **Snap-shut catch.** Two spring arms are cut into the lid near the front. A small V-shaped bump on each arm clicks into a matching notch in the groove wall. The bump's sloped faces let the lid be pulled open again.
- **Lid top.** A recessed panel with a 7-hex emblem, and a finger-grip slot near the front.
- **Label holder.** A raised U-shaped frame on the front face takes a 60 × 30 mm card, slid in from the top.
- **Stacking.** A low rounded lip on the rim fits into a 45° chamfer under the box above. Stacked boxes centre themselves and stay aligned.

## Printing

- **Orientation:** the box stands on its base; the lid lies flat, top facing up. The `.3mf` already has both parts placed this way.
- **No supports needed.** Every downward-facing surface is chamfered to 45°: the groove ceilings, the label rail and the stacking chamfer. The only flat overhangs left are under 1 mm: the tops of the catch notches, and a 0.2 mm ledge where the label rail's chamfer meets the front wall.
- **Clearances:** the lid is designed for a 0.3 mm gap (`gap`) on each side. If your printer runs tight or loose, change `gap` and re-export.
- Tested in CAD only. Print the lid and check the snap force before printing a batch.

## Size and parameters

Overall size: 100 × 130 × 50 mm, plus the 2.2 mm label frame and the 0.6 mm stacking lip.

| Parameter | Default | Meaning |
|---|---|---|
| `W`, `D`, `H` | 100, 130, 50 mm | Outer width (front face), depth (lid slide direction), height |
| `wall`, `base_t` | 3, 2 mm | Wall and floor thickness |
| `r` | 1.5 mm | Vertical corner radius |
| `groove_d`, `lip` | 1.2, 1.5 mm | Groove depth into the wall, and the wall above the groove |
| `lid_t`, `slot_h`, `gap` | 2, 2.4, 0.3 mm | Lid edge thickness, groove height, sliding clearance |
| `card_w`, `card_h`, `card_t` | 60, 30, 1 mm | Label card size and slot thickness |
| `rail_w`, `rail_p`, `lip_o` | 4, 2.2, 1.5 mm | Label rail width, how far it stands out, and how far its lip overlaps the card |

**Not fully parametric yet.** These parameters drive the box, cavity, grooves, lid plate, raised lid top, front block, label holder and stacking lip. The following are drawn at fixed coordinates and do **not** follow changes to `W`, `D`, `H`, `wall`, `lip` or `groove_d`:

- the snap bumps and catch notches
- the 45° roof profiles over the groove
- the positions of the hex emblem and finger grip

Changing `card_*`, `gap` or `r` is safe. Re-check the other parameters after changing them.

## Version history

| Version | Changes |
|---|---|
| v1 | Square box, plain sliding lid with arrows, stacking foot |
| v2 | 130 mm deep, label frame, corner stacking posts, snap-fit spring arms, hex lid |
| v3 | Support-free: 45° chamfers on the groove ceilings, label rail and stacking pockets; rounded edges |
| v4 (current) | Lid flush with the rim, front block filling the opening, rounded self-centering stacking lip |
