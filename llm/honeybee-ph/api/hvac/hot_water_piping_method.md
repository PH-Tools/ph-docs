# hot_water_piping_method

Honeybee-PH-HVAC: Hot Water Piping Calculation Methods.

**Source**: `honeybee_phhvac/hot_water_piping_method.py`

---

## UnknownPhHwPipingMethodError

No description available.

**Inherits from**: `Exception`

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `msg` | `format` | — |

---

## PhHwFixtureEffectiveness

Enumeration of hot water fixture effectiveness selections.

**Inherits from**: `enumerables.CustomEnum`

### Values

| Value | Meaning |
|-------|---------|
| `"1-STANDARD_FLOW"` | Standard-flow fixtures. |
| `"2-LOW_FLOW"` | Low-flow (EPA WaterSense) fixtures (default). |
| `"3-USER_DEFINED"` | The number given by ``fixture_effectiveness_value``. |

---

## PhHwUnitsOrFloors

Enumeration of the 'Count of units or floors' selection.

**Inherits from**: `enumerables.CustomEnum`

### Values

| Value | Meaning |
|-------|---------|
| `"1-PH_CASE"` | Use the PH case setting. |
| `"2-USER_DEFINED"` | Each drawn Pipe Trunk carries its own count (default). |

---

## PhHwPipingMethodIndividualPipes

Simplified Individual Pipes (WUFI-Passive method 1).

**Inherits from**: `_PhHwPipingMethodBase`

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `length_m` | — | The source-to-fixture pipe length (m). When None, the length is derived downstream from the drawn piping. Default: None. |
| `pipe_diameter_mm` | — | The nominal pipe diameter (mm). When None, the diameter is derived downstream from the drawn piping. Default: None. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `length_m` | `Optional[float]` | The source-to-fixture pipe length (m), or None to derive it from the drawn piping. |
| `pipe_diameter_mm` | `Optional[float]` | The nominal pipe diameter (mm), or None to derive it from the drawn piping. |
| `calc_method` | `int` | The WUFI-Passive piping calculation method number: 1. |

---

## PhHwPipingMethodSimplifiedCalculator

Simplified hot water piping calculator (WUFI-Passive method 2).

**Inherits from**: `_PhHwPipingMethodBase`

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `pipe_material` | `PhHvacPipeMaterial` | The pipe material. Default: 2-COPPER_L. |
| `pipe_diameter_mm` | — | The nominal pipe diameter (mm). Default: 25.4. |
| `num_bathrooms` | — | The number of bathrooms. Default: 1. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `pipe_diameter_mm` | `float` | The nominal pipe diameter (mm). |
| `num_bathrooms` | `int` | The number of bathrooms (a non-negative whole number). |
| `calc_method` | `int` | The WUFI-Passive piping calculation method number: 2. |

---

## PhHwPipingMethodCalculator

Hot water piping calculator, unit or floor method (WUFI-Passive method 3 or 4).

**Inherits from**: `_PhHwPipingMethodBase`

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `basis` | — | "unit" (method 3) or "floor" (method 4). Default: "unit". |
| `fixture_effectiveness` | `PhHwFixtureEffectiveness` | The fixture effectiveness selection. Default: 2-LOW_FLOW. |
| `fixture_effectiveness_value` | — | The fixture effectiveness (0 to 1), used under 3-USER_DEFINED. Default: 1.0. |
| `all_pipes_insulated` | `_strict_bool` | True if all pipes are insulated. Default: True. |
| `units_or_floors` | `PhHwUnitsOrFloors` | The 'Count of units or floors' selection. Default: 2-USER_DEFINED. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `basis` | `str` | The calculator basis: "unit" or "floor". |
| `fixture_effectiveness_value` | `float` | The fixture effectiveness (0 to 1), used under 3-USER_DEFINED. |
| `calc_method` | `int` | The WUFI-Passive piping calculation method number: 3 (unit) or 4 (floor). |

---

## PhHwPipingMethodBuilder

Factory for hot water piping calculation method objects.

### Methods

#### *classmethod* from_calc_method(_calc_method)

Build a default method object for a WUFI-Passive method number (1-4).

| Arg | Type | Description |
|-----|------|-------------|
| `_calc_method` | `int` | — |

**Returns**: `_PhHwPipingMethodBase`

---
