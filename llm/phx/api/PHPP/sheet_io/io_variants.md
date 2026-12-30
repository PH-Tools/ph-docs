# io_variants

Controller Class for the PHPP "Variants" worksheet.

**Source**: `PHX/io_variants.py`

---

## VariantAssemblyLayerName

Variants Assembly PHPP ID.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `phpp_id` | — | — |

---

## VariantWindowTypeName

Variants Window Type PHPP ID.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `phpp_id` | — | — |

---

## VariantSlot

One slot for an Assembly or a Window Type, as it is on the Variants worksheet.

---

## Variants

IO Controller for the PHPP "Variants" worksheet.

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `xl` | — | — |
| `shape` | — | — |

### Methods

#### get_results_section_start(_start_row, _read_length)

Return the row number of the results section header.

| Arg | Type | Description |
|-----|------|-------------|
| `_start_row` | — | — |
| `_read_length` | — | — |

#### get_user_input_section_start(_start_row, _read_length)

Return the row number of the user-input section header.

| Arg | Type | Description |
|-----|------|-------------|
| `_start_row` | — | — |
| `_read_length` | — | — |

#### get_assembly_layers_start(_row_start, _rows)

Return the row number of the start of the Building Assembly Layers variant section.

| Arg | Type | Description |
|-----|------|-------------|
| `_row_start` | — | — |
| `_rows` | — | — |

#### get_window_types_start(_row_start, _rows)

Return the row number of the start of the Window Types input section.

| Arg | Type | Description |
|-----|------|-------------|
| `_row_start` | — | — |
| `_rows` | — | — |

#### get_ventilation_start(_row_start, _rows)

Return the row number of the start of the Ventilation input section.

| Arg | Type | Description |
|-----|------|-------------|
| `_row_start` | — | — |
| `_rows` | — | — |

#### get_ventilation_input_item_rows()

Return a dict of the input items and their row-numbers for the ventilation items.

#### write_assembly_layer(_assembly_name, _assembly_num)

Write a new assembly layer to the Variants worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `_assembly_name` | — | — |
| `_assembly_num` | — | — |

#### write_assembly_layers(_assembly_names)

Write the Assembly names to the Variants worksheet. A name that is already there keeps its slot.

| Arg | Type | Description |
|-----|------|-------------|
| `_assembly_names` | — | The name of every Assembly. Two that share a name get two slots. |

#### get_window_type_slots(_rows)

Return the (ID letter, row number) of every slot in the Window Types input section, in order.

| Arg | Type | Description |
|-----|------|-------------|
| `_rows` | — | — |

#### write_window_type(_window_type_name, _window_type_num)

Write a Window Type name to one slot on the Variants worksheet, counting slots from 0.

| Arg | Type | Description |
|-----|------|-------------|
| `_window_type_name` | — | — |
| `_window_type_num` | — | — |

#### write_window_types(_window_type_names)

Write each distinct Window Type name to its own slot on the Variants worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `_window_type_names` | — | The names to write. Repeats are written once, and blank names are ignored. |

#### get_window_type_phpp_ids()

Return the PHPP ID of every Window Type now on the Variants worksheet, keyed by name.

#### get_assembly_layer_phpp_ids()

Return a list of the Variants PHPP-ids for all assembly layers.

#### get_variant_results_data(_num_variants)

Return the data from the Variants worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `_num_variants` | — | — |

---
