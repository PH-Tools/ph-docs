# shading_rows

Model class for a PHPP Shading/Shading-Entry row

**Source**: `PHX/shading_rows.py`

---

## ShadingRow

Model class for a single Window's Shading entry row.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `values` | — | The value of each input PHX writes, by its field name in the shape file. None if the model has none. |

### Methods

#### *classmethod* from_aperture_element(_shape, _element)

Create the row of a window. Its installation depth is the reveal, if none is authored.

| Arg | Type | Description |
|-----|------|-------------|
| `_shape` | — | — |
| `_element` | — | — |

#### reveal_from_earlier_export(_cells)

Return the reveal fields, if the cells hold the reveal that is now left out. PHX wrote them, not the user.

| Arg | Type | Description |
|-----|------|-------------|
| `_cells` | — | — |

#### create_xl_items(_sheet_name, _row_num, _leave)

Returns a list of the XL Items to write for this Surface Entry

| Arg | Type | Description |
|-----|------|-------------|
| `_sheet_name` | — | (str) The name of the worksheet to write to. |
| `_row_num` | — | (int) The row number to build the XlItems for |
| `_leave` | — | (Collection[str]) The fields whose cells must stay as they are. |

---
