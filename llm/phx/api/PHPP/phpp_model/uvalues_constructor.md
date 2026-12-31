# uvalues_constructor

Data-entry constructor for the U-Values Worksheet.

**Source**: `PHX/uvalues_constructor.py`

---

## LayerRow

One layer row of a block, with the (name, conductivity, share of the area) of each section.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `resistance` | — | Return the resistance (m2K/W) of a row with one section, or 0 with no conductivity, as PHPP does. |

---

## ConstructorBlock

A single U-Value/Constructor entry block.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `r_si_selector` | — | Return the PHPP orientation-selector string (Rsi) for the block's face-type. |
| `r_se_selector` | — | Return the PHPP adjacency-selector string (Rse) for the block's exterior exposure. |
| `max_layers` | — | Return the number of layer rows in a block. |
| `combines_layers` | — | Return True if the Assembly has more layers than a PHPP block has rows. |
| `combines_materials` | — | Return True if the sections of a PHPP block cannot describe the divided layers of the Assembly. |

### Methods

#### is_mass_material(_layer)

Return True if the Layer is an SD 'Mass' Layer.

| Arg | Type | Description |
|-----|------|-------------|
| `_layer` | — | — |

#### create_xl_items(_sheet_name, _start_row)

Convert the PHX-Construction into a list of XLItems for writing to the PHPP.

| Arg | Type | Description |
|-----|------|-------------|
| `_sheet_name` | — | — |
| `_start_row` | — | — |

---
