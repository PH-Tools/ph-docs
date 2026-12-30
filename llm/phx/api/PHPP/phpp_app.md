# phpp_app

Controller for managing the PHPP Connection.

**Source**: `PHX/phpp_app.py`

---

## PHPPConnection

Interface for a PHPP Excel Document.

### Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `xl` | — | — |
| `version` | `get_phpp_version` | — |
| `easyPh` | `is_easyPh` | — |
| `verification` | `Verification` | — |
| `climate` | `Climate` | — |
| `u_values` | `UValues` | — |
| `components` | `Components` | — |
| `areas` | `Areas` | — |
| `ground` | `Ground` | — |
| `windows` | `Windows` | — |
| `shading` | `Shading` | — |
| `addnl_vent` | `AddnlVent` | — |
| `heating` | `HeatingDemand` | — |
| `heating_load` | `HeatingPeakLoad` | — |
| `cooling` | `CoolingDemand` | — |
| `cooling_load` | `CoolingPeakLoad` | — |
| `ventilation` | `Ventilation` | — |
| `summ_vent` | `SummVent` | — |
| `hot_water` | `HotWater` | — |
| `electricity` | `Electricity` | — |
| `variants` | `Variants` | — |
| `per` | `PER` | — |
| `overview` | `Overview` | — |
| `use_non_res` | `UseNonRes` | — |
| `elec_non_res` | `ElecNonRes` | — |
| `ihg_non_res` | `IhgNonRes` | — |
| `cooling_units` | `CoolingUnits` | — |
| `solar_dhw` | `SolarDHW` | — |
| `solar_pv` | `SolarPV` | — |

### Methods

#### get_data_worksheet()

Return the 'Data' worksheet from the active PHPP file, support English, German, Spanish.

#### get_phpp_version(_search_col, _row_start, _row_end)

Find the PHPP Version and Language of the active xl-file.

| Arg | Type | Description |
|-----|------|-------------|
| `_search_col` | — | — |
| `_row_start` | — | — |
| `_row_end` | — | — |

#### is_easyPh()

Return True if the active PHPP file is an 'easyPH' file.

#### phpp_version_equals_phx_phi_cert_version(_phx_variant)

Return True if the PHX PHI Certification Version and the PHPP Version match.

| Arg | Type | Description |
|-----|------|-------------|
| `_phx_variant` | — | — |

#### check_project_variants(phx_project)

Refuse, before anything is written, a project with more than one Variant.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_certification_config(phx_project)

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_climate_data(phx_project)

Select the variant's climate on the PHPP 'Climate' worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### check_project_constructions(phx_project)

Refuse, before anything is written, a project in which a surface would get no U-value.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_constructions(phx_project)

Write all of the opaque constructions to the PHPP 'U-Values' worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### check_project_window_types(phx_project)

Refuse, before anything is written, a project with windows that would get no frame or glazing.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_window_components(phx_project)

Write all of the frame and glass constructions from a PhxProject to the PHPP 'Components' worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_ventilation_components(phx_project)

Write the ventilators that serve a Space, and the exhaust units, to the PHPP 'Components' worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_tfa(phx_project)

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### check_project_custom_groups(phx_project)

Refuse, before anything is written, a project that needs more custom area groups than PHPP has.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_opaque_surfaces(phx_project)

Write all of the opaque surfaces from a PhxProject to the PHPP 'Areas' worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### check_project_ground(phx_project)

Refuse, before anything is written, a project whose Foundations the PHPP 'Ground' worksheet cannot take.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_ground(phx_project)

Write the project's single Foundation to building section 1 of the PHPP 'Ground' worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_thermal_bridges(phx_project)

Write all of the thermal-bridge elements of a PhxProject to the PHPP 'Areas' worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_window_surfaces(phx_project)

Write all of the window surfaces from a PhxProject to the PHPP 'Windows' worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_window_shading(phx_project)

Write the shading data of each window on the PHPP 'Windows' worksheet to the 'Shading' worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### check_project_ventilators(phx_project)

Refuse, before anything is written, a project with more ventilators than PHPP has rows for.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_ventilators(phx_project)

Write the used Ventilator Units and the exhaust units of a PhxProject to the 'Additional Vent' worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_vent_ducting(phx_project)

Write duct sections between ventilation units and the thermal envelope to PHPP.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | Project containing the ventilation ducting. |

#### write_project_spaces(phx_project)

Write the PH-Spaces of a PhxProject, and a row for each exhaust unit, to the 'Additional Vent' worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_ventilation_type(phx_project)

Write the ventilation type (balanced, extract air or window) to the PHPP 'Ventilation' worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_summer_ventilation(phx_project)

Write each Variant's summer heat-recovery mode and window ventilation to the PHPP 'SummVent' worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_volume(phx_project)

Write the Vn50 and Vv to the PHPP 'Ventilation Worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_airtightness(phx_project)

Write the Airtightness data to the PHPP 'Ventilation' worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_hot_water(phx_project)

Write the Hot Water data to the PHPP 'DHW+Distribution' worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_project_res_elec_appliances(phx_project)

Write out all of the detailed residential appliances to the "Electricity" Worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_non_res_utilization_profiles(phx_project)

Write out all of the Utilization patterns to the "Use non-res" Worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_non_res_space_lighting(phx_project)

Write out all of the Space Lighting values to the "Electricity non-res" Worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### write_non_res_IHG(phx_project)

Write out all of the Occupancy patterns to the "IHG non-res" Worksheet.

| Arg | Type | Description |
|-----|------|-------------|
| `phx_project` | — | — |

#### activate_variant_assemblies()

Link the Assemblies to the Variants worksheet, in place of their own layers.

#### activate_variant_windows()

Set the Frame and Glass Components to link to the Variants worksheet for all windows.

#### activate_variant_ventilation()

Set the ACH, Ventilation type to link to the Variants worksheet.

#### activate_variant_additional_vent()

Link the ventilator of the 'Additional Vent' unit to the Variants worksheet, if there is only one unit.

#### calculate()

Recalculate all the worksheets in the PHPP file.

---
