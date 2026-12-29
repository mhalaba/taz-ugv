# CAD files

| Folder or file | Contents |
|---|---|
| `taz-assembly.step` | Whole vehicle with the Starlink Mini |
| `parts/` | One STEP file per part to make, in the coordinates of the part |
| `starlink-variants/` | Plate and clamp for each Starlink terminal |
| `dxf/` | Cut files of the flat parts; the file name ends in the quantity |
| `source/` | Editable sources, see [source/README.md](source/README.md) |

- All files are in millimetres.
- `side-board-left` and `side-board-right` are the same sheet, so there is one DXF for both.
- The DXF files use layer `CUT` and have no kerf allowance.
- Welded parts are single solids. Their individual plates have to be measured from the STEP file; tube lengths are in the [cut list](../docs/cut-list.md).
- Bought parts are simplified outlines and appear in the assembly only.
