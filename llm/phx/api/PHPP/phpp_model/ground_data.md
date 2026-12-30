# ground_data

Model class for the PHPP 'Ground' worksheet: one PHX foundation as building-section-1 inputs.

**Source**: `PHX/ground_data.py`

---

## GroundExportError

Raised when a PHX foundation cannot be written to the PHPP 'Ground' worksheet.

**Inherits from**: `Exception`

---

## GroundFoundationBlock

One PHX foundation, plus the site's soil, as the inputs of PHPP 'Ground' building section 1.

### Methods

#### check()

Raise GroundExportError if the 'Ground' worksheet cannot take this foundation. Reads no workbook.

#### create_xl_items(_sheet_name, _header_row)

Return the XlItems for the foundation, located relative to the 'Floor slab type' header row.

| Arg | Type | Description |
|-----|------|-------------|
| `_sheet_name` | — | The name of the worksheet to write to. |
| `_header_row` | — | The worksheet row of the located 'Floor slab type' header. |

#### list_mislabelled(_xl_items, _header_row)

Return each cell that got a value in another unit than the one PHPP shows beside it.

| Arg | Type | Description |
|-----|------|-------------|
| `_xl_items` | — | — |
| `_header_row` | — | — |

---
