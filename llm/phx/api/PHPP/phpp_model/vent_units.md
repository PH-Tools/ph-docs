# vent_units

Model class for a single PHPP Addition Vent / Unit-Entry row.

**Source**: `PHX/vent_units.py`

---

## VentUnitRow

Model class for a single Ventilation Unit entry row.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `is_exhaust` | — | Return True if the unit stands for exhaust devices, and not for a ventilator. |

### Methods

#### create_xl_items(_sheet_name, _row_num)

Returns a list of the XL Items to write for this Surface Entry

| Arg | Type | Description |
|-----|------|-------------|
| `_sheet_name` | — | (str) The name of the worksheet to write to. |
| `_row_num` | — | (int) The row number to build the XlItems for |

---
