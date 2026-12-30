# summ_vent_data

Model classes for the PHPP 'SummVent' summer heat-recovery mode and window ventilation.

**Source**: `PHX/summ_vent_data.py`

---

## SummVentExportError

Raised when a summer heat-recovery mode cannot be mapped to PHPP.

**Inherits from**: `ValueError`

---

## SummerHrvMode

A PHX summer heat-recovery mode mapped to the PHPP 'SummVent' checkbox group.

### Methods

#### create_xl_items(_sheet_name, _header_row)

Return the four checkbox XlItems located relative to the section header row.

| Arg | Type | Description |
|-----|------|-------------|
| `_sheet_name` | — | — |
| `_header_row` | — | — |

---

## WindowAirChange

A window ventilation air change rate for one PHPP 'SummVent' input cell.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `is_modeled` | — | — |

### Methods

#### create_xl_item(_sheet_name, _row)

Return the XlItem with the modeled air change rate.

| Arg | Type | Description |
|-----|------|-------------|
| `_sheet_name` | — | — |
| `_row` | — | — |

#### create_empty_phpp_xl_item(_sheet_name, _row, _result_row)

Return the XlItem with what an empty PHPP of this version has: a link to PHPP's own result, or 0.

| Arg | Type | Description |
|-----|------|-------------|
| `_sheet_name` | — | — |
| `_row` | — | — |
| `_result_row` | — | — |

---
