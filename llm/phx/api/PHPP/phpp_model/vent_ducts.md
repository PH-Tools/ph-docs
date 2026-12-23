# vent_ducts

Model class for a single PHPP Additional Ventilation duct row.

**Source**: `PHX/vent_ducts.py`

---

## VentDuctRow

A single duct entry in the PHPP Additional Ventilation worksheet.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `phpp_vent_unit_numbers` | — | Every PHPP ventilation unit the duct serves. |

### Methods

#### create_xl_items(_sheet_name, _row_num)

Build the Excel items for one PHPP duct entry row.

| Arg | Type | Description |
|-----|------|-------------|
| `_sheet_name` | — | Worksheet name to write. |
| `_row_num` | — | Worksheet row number for the duct entry. |

---
