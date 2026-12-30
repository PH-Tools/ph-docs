# vent_space

Model class for a single PHPP Addition Vent / Space(room)-Entry row.

**Source**: `PHX/vent_space.py`

---

## VentSpaceRow

Model class for a single Ventilation Space/Room entry row.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `has_area_in_place_of_zero` | — | Return True if the Space has an airflow but no area, so its row gets AREA_IN_PLACE_OF_ZERO. |

### Methods

#### create_xl_items(_sheet_name, _row_num)

Returns a list of the XL Items to write for this Surface Entry

| Arg | Type | Description |
|-----|------|-------------|
| `_sheet_name` | — | (str) The name of the worksheet to write to. |
| `_row_num` | — | (int) The row number to build the XlItems for |

---

## ExhaustVentRow

The Room row of an exhaust unit. PHPP takes the airflow of a unit from its Room rows only.

### Methods

#### create_xl_items(_sheet_name, _row_num)

Return the XL Items of the row. It fills the same columns as a Space, so nothing of an earlier one is left.

| Arg | Type | Description |
|-----|------|-------------|
| `_sheet_name` | — | — |
| `_row_num` | — | — |

---
