# phius

Phius Certification Data Class

**Source**: `honeybee_ph/phius.py`

---

## PhiusBuildingCertificationProgram

Phius building certification program type enumeration.

**Inherits from**: `enumerables.CustomEnum`

---

## PhiusBuildingCategoryType

Phius building category type enumeration.

**Inherits from**: `enumerables.CustomEnum`

---

## PhiusBuildingUseType

Phius building use type enumeration.

**Inherits from**: `enumerables.CustomEnum`

---

## PhiusBuildingStatus

Phius building status enumeration.

**Inherits from**: `enumerables.CustomEnum`

---

## PhiusBuildingType

Phius building type enumeration.

**Inherits from**: `enumerables.CustomEnum`

---

## PhiusCertification

Phius certification configuration and performance targets for a building.

**Inherits from**: `_base._Base`

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `localization_selection_type` | `int` | Where the space conditioning limits come from. 1 = "Calculate from climate data" in METr, 2 = user defined (the PHIUS2021_* values below). Default: 2. |
| `PHIUS2021_heating_demand` | `float` | PHIUS 2021 heating demand target (kWh/m2/yr). |
| `PHIUS2021_cooling_demand` | `float` | PHIUS 2021 cooling demand target (kWh/m2/yr). |
| `PHIUS2021_heating_load` | `float` | PHIUS 2021 heating load target (W/m2). |
| `PHIUS2021_cooling_load` | `float` | PHIUS 2021 cooling load target (W/m2). |
| `int_gains_evap_per_person` | `int` | Evaporative internal gains per person (W/person). |
| `int_gains_flush_heat_loss` | `bool` | Whether to account for flush heat loss. |
| `int_gains_num_toilets` | `int` | Number of toilets in the building. |
| `int_gains_toilet_room_util_pat` | `Optional[unknown]` | Toilet room utilization pattern name. |
| `int_gains_use_school_defaults` | `bool` | Whether to use school default internal gains. |
| `int_gains_dhw_marginal_perf_ratio` | `Optional[unknown]` | DHW marginal performance ratio. |
| `icfa_override` | `float | None` | Manual override for interior conditioned floor area. |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `certification_program` | `PhiusBuildingCertificationProgram` | The Phius certification program for this building. |
| `building_category_type` | `PhiusBuildingCategoryType` | The Phius building category type (residential or non-residential). |
| `building_use_type` | `PhiusBuildingUseType` | The Phius building use type (residential, school, office, etc.). |
| `building_status` | `PhiusBuildingStatus` | The Phius building status (planning, construction, or complete). |
| `building_type` | `PhiusBuildingType` | The Phius building type (new construction, retrofit, or mixed). |

### Methods

#### move(moving_vec3D)

Move the Phius Certification Object along a vector.

| Arg | Type | Description |
|-----|------|-------------|
| `moving_vec3D` | `Vector3D` | A Vector3D with the direction and distance to move the ray. |

**Returns**: `PhiusCertification`

#### rotate(axis_vec3D, angle_degrees, origin_pt3D)

Rotate the Phius Certification Object by a certain angle around an axis and origin.

| Arg | Type | Description |
|-----|------|-------------|
| `axis_vec3D` | `Vector3D` | A Vector3D axis representing the axis of rotation. |
| `angle_degrees` | `float` | An angle for rotation in degrees. |
| `origin_pt3D` | `Point3D` | A Point3D for the origin around which the object will be rotated. |

**Returns**: `PhiusCertification`

#### rotate_xy(angle_degrees, origin_pt3D)

Rotate the Phius Certification Object counterclockwise in the XY plane by a certain angle.

| Arg | Type | Description |
|-----|------|-------------|
| `angle_degrees` | `float` | An angle in degrees. |
| `origin_pt3D` | `Point3D` | A Point3D for the origin around which the object will be rotated. |

**Returns**: `PhiusCertification`

#### reflect(plane)

Reflect the Phius Certification Object across a plane.

| Arg | Type | Description |
|-----|------|-------------|
| `plane` | `Plane` | A Plane representing the plane across which to reflect. |

**Returns**: `PhiusCertification`

#### scale(scale_factor, origin_pt3D)

Scale the Phius Certification Object by a factor from an origin point.

| Arg | Type | Description |
|-----|------|-------------|
| `scale_factor` | `float` | A number representing how much the object should be scaled. |
| `origin_pt3D` | `Optional[Point3D]` | A Point3D representing the origin from which to scale. If None, it will be scaled from the World origin (0, 0, 0). |

**Returns**: `PhiusCertification`

---
