# io_exceptions

Exceptions used by the IO classes.

**Source**: `PHX/io_exceptions.py`

---

## FindSectionMarkerException

Raised when a section marker string cannot be found in a worksheet column.

**Inherits from**: `Exception`

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `msg` | — | — |

---

## PerReferenceAreaException

Raised when the PER reference area (TFA or footprint) cannot be found.

**Inherits from**: `Exception`

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `msg` | — | — |

---

## ReadDataException

Raised when a value cannot be read from a PHPP worksheet cell.

**Inherits from**: `Exception`

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `msg` | — | — |

---

## PipeHeaderNotFoundException

Raised when the 'DHW+Distribution' worksheet has no header for the branch or the circulation pipes.

**Inherits from**: `Exception`

---

## ResolveComponentIDException

Raised when a component's PHPP ID cannot be built because its ID cell is empty.

**Inherits from**: `Exception`

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `msg` | — | — |

---

## UValuesCapacityException

Raised when a project has more Assemblies than the PHPP 'U-Values' worksheet has blocks for.

**Inherits from**: `Exception`

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `required` | — | — |
| `available` | — | — |
| `msg` | — | — |

---

## SurfaceAssemblyException

Raised when a surface uses an Assembly that is not in the project, so it would get no U-value.

**Inherits from**: `Exception`

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `surface_names` | — | — |
| `msg` | — | — |

---

## VentilatorCapacityException

Raised when a project has more ventilators than a PHPP worksheet has rows for.

**Inherits from**: `Exception`

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `required` | — | — |
| `available` | — | — |
| `msg` | — | — |

---

## ExhaustUnitCapacityException

Raised when the exhaust devices of a project do not fit on 'Additional Vent' with their duct rows.

**Inherits from**: `Exception`

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `msg` | — | — |

---

## WindowTypeCapacityException

Raised when windows would be written without a frame or glazing, because the PHPP list is too short.

**Inherits from**: `Exception`

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `required` | — | — |
| `available` | — | — |
| `without_row` | — | — |
| `msg` | — | — |

---

## SeveralVariantsException

Raised when a project has more than one Variant: a PHPP describes one building.

**Inherits from**: `Exception`

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `variant_names` | — | — |
| `msg` | — | — |

---

## PHPPDataMissingException

Raised when a required PHPP field returns None.

**Inherits from**: `Exception`

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `msg` | — | — |

---
