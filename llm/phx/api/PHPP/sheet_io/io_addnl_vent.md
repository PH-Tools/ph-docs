# io_addnl_vent

Controller Class for the PHPP "Additional Vent" worksheet.

**Source**: `PHX/io_addnl_vent.py`

---

## Spaces

Reads and writes ventilation space data in the PHPP 'Additional Vent' worksheet.

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `xl` | — | — |
| `shape` | — | — |

### Methods

#### find_section_header_row(_row_start, _row_end)

Return the row number of the 'Rooms' section header.

| Arg | Type | Description |
|-----|------|-------------|
| `_row_start` | — | — |
| `_row_end` | — | — |

#### find_section_first_entry_row()

Return the row number of the very first user-input entry row in the 'Rooms' section.

#### find_section_shape()

#### find_section_last_entry_row(_read_length)

Return the row number of the last user-input entry row in the 'Rooms' section.

| Arg | Type | Description |
|-----|------|-------------|
| `_read_length` | — | — |

---

## VentilatorDeviceUsage

Convenience class for organizing and cleaning the data.

### Methods

#### *classmethod* from_phpp_data_row(row)

Create a new instance from a row of data from PHPP.

| Arg | Type | Description |
|-----|------|-------------|
| `row` | — | — |

---

## VentUnits

Reads and writes ventilation unit data in the PHPP 'Additional Vent' worksheet.

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `xl` | — | — |
| `shape` | — | — |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `section_header_row` | — | Return the row number of the 'Area input' section header. |
| `section_first_entry_row` | — | Return the row number of the very first user-input entry row in the 'Area input' section. |
| `section_last_entry_row` | — | Return the row number of the last user-input entry row in the 'Area input' section. |

### Methods

#### find_section_header_row(_row_start, _row_end)

Return the row number of the 'Vent-Units' section header.

| Arg | Type | Description |
|-----|------|-------------|
| `_row_start` | — | — |
| `_row_end` | — | — |

#### find_section_first_entry_row()

Return the row number of the very first user-input entry row in the 'Vent Unit' section.

#### find_section_last_entry_row(_rows)

Return the row number of the very last user-input entry row in the 'Vent Unit' section.

| Arg | Type | Description |
|-----|------|-------------|
| `_rows` | — | — |

#### find_section_shape()

#### count_entry_rows()

Return the number of unit rows on the worksheet, including rows the user added.

#### get_unit_numbers_in_row_order(_count)

Return the PHPP number of the first '_count' unit rows, or of all of them if there are fewer.

| Arg | Type | Description |
|-----|------|-------------|
| `_count` | — | — |

#### get_vent_unit_num_by_phpp_id(_phpp_id)

Return the phpp-number of the Ventilation unit from the Additional Ventilation worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `_phpp_id` | — | (str): The phpp style id name (ie: "01ud-MyVentUnit") of the ventilation unit to find. |

#### get_ventilation_units()

Return a tuple of VentilatorDeviceUsage objects from the PHPP worksheet.

---

## VentDucts

Reads and writes ventilation duct data in the PHPP 'Additional Vent' worksheet.

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `xl` | — | — |
| `shape` | — | — |

### Methods

#### find_section_header_row(_row_start, _row_end)

Return the row number of the ventilation-duct section header.

| Arg | Type | Description |
|-----|------|-------------|
| `_row_start` | — | — |
| `_row_end` | — | — |

#### find_section_first_entry_row()

Return the row number of the very first user-input entry row in the 'Ducts' section.

#### find_section_last_entry_row(_rows)

Return the row number of the very last user-input entry row in the 'Ducts' section.

| Arg | Type | Description |
|-----|------|-------------|
| `_rows` | — | — |

#### find_section_shape()

#### count_entry_rows()

Return the number of duct rows on the worksheet, including rows the user added.

---

## AddnlVent

IO Controller for the PHPP Additional Vent worksheet.

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `xl` | — | — |
| `shape` | — | — |
| `spaces` | `Spaces` | — |
| `vent_units` | `VentUnits` | — |
| `vent_ducts` | `VentDucts` | — |

### Methods

#### write_spaces(_spaces)

Write VentSpaceRow and ExhaustVentRow objects to the Additional Vent worksheet. Return how many fit.

| Arg | Type | Description |
|-----|------|-------------|
| `_spaces` | — | — |

#### write_vent_units(_vent_units)

Write VentUnitRow objects to the PHPP Additional Vent worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `_vent_units` | — | — |

#### write_vent_ducts(_vent_ducts)

Write VentDuctRow objects to the PHPP Additional Vent worksheet, and any ExhaustDuctRow in the last rows.

| Arg | Type | Description |
|-----|------|-------------|
| `_vent_ducts` | — | — |

#### activate_variants(variants_worksheet_name, vent_unit_range)

Link the ventilation unit to the Variants worksheet, if there is only one unit.

| Arg | Type | Description |
|-----|------|-------------|
| `variants_worksheet_name` | — | — |
| `vent_unit_range` | — | — |

#### get_ventilation_units()

Return a list of Ventilation Units found in the Worksheet.

#### read_space_data()

Return all of the Space data from the worksheet.

---
