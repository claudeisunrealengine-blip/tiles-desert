Desert Tiles
16 original 16x16 desert tiles, drawn in code (CC0). Palette: 16 colours.

Files:
- tiles/: 16px PNG per tile
- sheet-16.png: 128x32 sheet, 8 columns x 2 rows, row-major in the order below
- preview.png: sheet at 4x for a quick look
- manifest.json, LICENSE.txt, tiles-family.zip

Notes: edge and corner tiles are simple borders, not seamless autotile transitions. Sand ground and the dune prop are close in value; check at 100%.

| Tile | 16px | Notes |
| --- | --- | --- |
| ground_a | tiles/ground_a.png | sand |
| ground_b | tiles/ground_b.png | sand |
| ground_c | tiles/ground_c.png | sand |
| path | tiles/path.png | dirt |
| edge_n | tiles/edge_n.png | edge |
| edge_w | tiles/edge_w.png | edge |
| edge_e | tiles/edge_e.png | edge |
| edge_s | tiles/edge_s.png | edge |
| prop_tall | tiles/prop_tall.png | cactus |
| prop_round | tiles/prop_round.png | dune |
| prop_rock | tiles/prop_rock.png | rock |
| prop_log | tiles/prop_log.png | bleached bone |
| detail_a | tiles/detail_a.png | gold speck |
| water_or_ice | tiles/water_or_ice.png | oasis pool |
| drift_or_patch | tiles/drift_or_patch.png | rust patch |
| corner_in | tiles/corner_in.png | inner corner |

Rebuild: node scripts/tiles-family-gen.mjs desert
Deterministic: each tile's seed comes from its name, so reruns give the same output.
