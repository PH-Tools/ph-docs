# exhaust_vent

Exhaust devices (kitchen hoods, dryers, user-defined) as PHPP ventilation units.

**Source**: `PHX/exhaust_vent.py`

---

## ExhaustVentUnit

One or more identical exhaust devices, as one PHPP ventilation unit.

---

## ExhaustDuctRow

An 'Additional Vent' duct row with a quantity of 0 and no duct, only the marks of the exhaust units.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `mark_columns_of_units` | — | The columns that assign a duct to one of the exhaust units. |

### Methods

#### create_xl_items(_sheet_name, _row_num)

Build the Excel items for the row.

| Arg | Type | Description |
|-----|------|-------------|
| `_sheet_name` | — | — |
| `_row_num` | — | — |

---
