# Stackable Storage Box with Snap-Shut Sliding Lid

A 3D-printable storage box with a sliding lid that snaps shut, a label holder on the front, and a self-centering stacking edge. Both parts print without supports.

| Closed | Lid sliding open |
|---|---|
| ![Stackable box with the lid closed](images/render_closed.jpg) | ![Stackable box with the lid slid partly open](images/render_open.jpg) |

Designed by **Mark Castelluccio**. The model was built in [SolidCraft](https://solidcraft.io/) by [Claude Code](https://claude.com/claude-code), Anthropic's AI coding agent, which drove SolidCraft through its MCP server from Mark's descriptions and reference photos. Inspired by Print N Repeat; see [Credits](#credits).

## Files

| File | Use |
|---|---|
| `stackable_box.sc` | SolidCraft source: full feature timeline and parameters |
| `stackable_box.3mf` | Ready to print: box and lid laid flat on their print faces |
| `stackable_box.step` | Neutral CAD exchange format |
| `print/stackable_box_box.stl`, `print/stackable_box_lid.stl` | One STL per part, already on its print face, for slicers without 3MF support |
| `versions/` | Earlier design iterations (v1 to v4) |

## Features

- **Sliding lid, flush with the box top.** The lid's 2 mm edges run in grooves in the side and back walls. Its raised centre sits level with the rim, and its front block fills the front opening flush with the box's front face.
- **Snap-shut catch.** Two spring arms are cut into the lid near the front. A small V-shaped bump on each arm clicks into a matching notch in the groove wall. The bump's sloped faces let the lid be pulled open again.
- **Lid top.** A recessed panel with a 7-hex emblem, and a finger-grip slot near the front.
- **Label holder.** A raised U-shaped frame on the front face takes a 60 × 30 mm card, slid in from the top.
- **Stacking.** A low rounded lip on the rim fits into a 45° chamfer under the box above. Stacked boxes centre themselves and stay aligned.

## Printing

- **Orientation:** the box stands on its base; the lid lies flat, top facing up. The `.3mf` and the STLs already have both parts placed this way.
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
| `arm_w`, `slit_w`, `slit_l` | 2.5, 1, 28 mm | Spring arm width, slit width, slit length |
| `bump_h`, `bump_len`, `bump_y`, `bump_t` | 0.7, 6, 6, 0.7 mm | Snap bump reach, length, position from the front, thickness |
| `notch_c` | 0.2 mm | Clearance between the snap bump and its catch notch |
| `ridge_w` | 1 mm | Stacking lip width and height; the bottom chamfer is `ridge_w + 0.4 mm` |
| `panel_in`, `panel_front`, `panel_r`, `panel_d` | 8, 20, 5, 0.4 mm | Lid panel inset from the sides and from the front, corner radius, depth |
| `hex_r`, `hex_web`, `hex_d` | 6.5, 1.2, 0.6 mm | Hex emblem cell size, web between cells, depth |
| `grip_l`, `grip_w`, `grip_y`, `grip_d` | 36, 5, 11, 1 mm | Finger grip length, width, position from the front, depth |
| `soft_r` | 0.6 mm | Round-over radius on the lid top and label rails |

The design is **fully parametric**. Every sketch is placed by parameter expressions or dimensions and ends with no free degrees of freedom; every feature size is an expression; every fillet and chamfer edge follows its parameters. The derived parameters `lid_e`, `groove_x`, `hex_hw`, `hex_p`, `hex_dy` and `hex_cy` are calculated from the ones above; change those, not the derived ones.

Checked by rebuilding at 120 × 150 × 70 mm with 3.4 mm walls, and at 80 × 100 × 40 mm with a 50 × 22 mm card. Both rebuilt with no feature errors and the same face counts, and the lid did not touch the box. To make another size, open `stackable_box.sc` in SolidCraft, change the parameters, and export a new `.3mf`. Or from a shell:

```
solidcraft-cli run --in stackable_box.sc --param W=80mm --param D=100mm --param H=40mm --out box_small.3mf
```

The command line writes the parts where they sit in the model, with the lid in place on the box. Use your slicer's auto-arrange to separate them; both already face the right way up for printing.

## Version history

| Version | Changes |
|---|---|
| v1 | Square box, plain sliding lid with arrows, stacking foot |
| v2 | 130 mm deep, label frame, corner stacking posts, snap-fit spring arms, hex lid |
| v3 | Support-free: 45° chamfers on the groove ceilings, label rail and stacking pockets; rounded edges |
| v4 | Lid flush with the rim, front block filling the opening, rounded self-centering stacking lip |
| v5 (current) | Fully parametric: snap catch, groove roofs, lid panel, hex emblem, grip and stacking lip all driven by parameters. The geometry at the default size is identical to v4 |

## Credits

- **Inspiration:** [Print N Repeat](https://www.youtube.com/@printnrepeat), whose video [*Claude Can Design ANYTHING in This FREE CAD Software!*](https://www.youtube.com/watch?v=C7cZ_wLDjIs) shows a stackable storage box with a sliding lid designed with AI in SolidCraft. Their own model is on [MakerWorld](https://makerworld.com/en/models/3672527-stackable-storage-box). This design was modelled independently from photos of their box and contains none of their files. All rights in their video and model remain with them.
- **CAD:** [SolidCraft](https://solidcraft.io/).
- **AI assistance:** modelled with [Claude Code](https://claude.com/claude-code) (Anthropic) driving SolidCraft through its MCP server, directed and reviewed by Mark Castelluccio.

## License

© 2026 Mark Castelluccio. This design and its files are licensed under the [Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). You may print, share and remix it for non-commercial purposes if you give credit and link back to this repository. The full text is in [`LICENSE`](LICENSE).
