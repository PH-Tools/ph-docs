# shape_model

Data model of the PHPP 'Shape' (worksheet names and input column names).

**Source**: `PHX/shape_model.py`

---

## InputItem

No description available.

**Inherits from**: `BaseModel`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `xl_range` | — | — |

---

## VerificationInputItem

No description available.

**Inherits from**: `BaseModel`

---

## Verification

No description available.

**Inherits from**: `BaseModel`

---

## VariantWindows

No description available.

**Inherits from**: `BaseModel`

---

## VariantAssemblies

No description available.

**Inherits from**: `BaseModel`

---

## VariantVentilationInputItemNames

No description available.

**Inherits from**: `BaseModel`

---

## VariantVentilation

No description available.

**Inherits from**: `BaseModel`

---

## VariantInputHeader

No description available.

**Inherits from**: `BaseModel`

---

## VariantResultsHeader

No description available.

**Inherits from**: `BaseModel`

---

## Variants

No description available.

**Inherits from**: `BaseModel`

---

## ClimateNamedRanges

No description available.

**Inherits from**: `BaseModel`

---

## ClimateDefinedRanges

No description available.

**Inherits from**: `BaseModel`

---

## ClimateValidationRange

No description available.

**Inherits from**: `BaseModel`

---

## ClimateLibraryValidationRanges

No description available.

**Inherits from**: `BaseModel`

---

## ClimateUserDefinedSelectors

No description available.

**Inherits from**: `BaseModel`

---

## ClimateActiveDatasetCol

No description available.

**Inherits from**: `BaseModel`

---

## ClimateActiveDataset

No description available.

**Inherits from**: `BaseModel`

---

## ClimateUDBlockCol

No description available.

**Inherits from**: `BaseModel`

---

## ClimateUDBlockRows

No description available.

**Inherits from**: `BaseModel`

---

## ClimateUDBlock

No description available.

**Inherits from**: `BaseModel`

---

## ClimateActiveBlock

No description available.

**Inherits from**: `BaseModel`

---

## Climate

No description available.

**Inherits from**: `BaseModel`

---

## UValuesRsiSelectors

The PHPP 'U-values' orientation selector strings which drive the interior surface resistance (Rsi).

**Inherits from**: `BaseModel`

---

## UValuesRseSelectors

The PHPP 'U-values' adjacency selector strings which drive the exterior surface resistance (Rse).

**Inherits from**: `BaseModel`

---

## UValuesConstructorInputs

No description available.

**Inherits from**: `BaseModel`

---

## UValuesConstructor

No description available.

**Inherits from**: `BaseModel`

---

## UValues

No description available.

**Inherits from**: `BaseModel`

---

## AreasDataInput

No description available.

**Inherits from**: `BaseModel`

---

## AreasSurfaceInputs

No description available.

**Inherits from**: `BaseModel`

---

## AreasThermalBridgeInputs

No description available.

**Inherits from**: `BaseModel`

---

## AreasThermalBridgeRows

No description available.

**Inherits from**: `BaseModel`

---

## AreasTemperatureFactors

The columns of the user-defined temperature reduction factors. PHPP 9 has one factor, and no such block.

**Inherits from**: `BaseModel`

---

## AreasSummaryRows

No description available.

**Inherits from**: `BaseModel`

---

## AreasSurfaceRows

No description available.

**Inherits from**: `BaseModel`

---

## AreasDefinedRanges

No description available.

**Inherits from**: `BaseModel`

---

## Areas

No description available.

**Inherits from**: `BaseModel`

---

## GroundSection

The column letters of one of the three side-by-side 'Ground' building sections.

**Inherits from**: `BaseModel`

---

## GroundInput

One 'Ground' input: its column role within a section, and its row offset from the located header.

**Inherits from**: `BaseModel`

---

## GroundInputs

No description available.

**Inherits from**: `BaseModel`

---

## GroundInputBlock

No description available.

**Inherits from**: `BaseModel`

---

## Ground

No description available.

**Inherits from**: `BaseModel`

---

## ComponentsGlazingsInputs

No description available.

**Inherits from**: `BaseModel`

---

## ComponentsFramesInputs

No description available.

**Inherits from**: `BaseModel`

---

## ComponentsVentilatorsInputs

No description available.

**Inherits from**: `BaseModel`

---

## ComponentsGlazings

Note: this is done differently for glazing than everywhere else because

**Inherits from**: `BaseModel`

---

## ComponentsFrames

No description available.

**Inherits from**: `BaseModel`

---

## ComponentsVentilators

No description available.

**Inherits from**: `BaseModel`

---

## Components

No description available.

**Inherits from**: `BaseModel`

---

## WindowWindowRowsColumns

No description available.

**Inherits from**: `BaseModel`

---

## WindowWindowRows

No description available.

**Inherits from**: `BaseModel`

---

## WindowWindowRowsEnd

No description available.

**Inherits from**: `BaseModel`

---

## Windows

No description available.

**Inherits from**: `BaseModel`

---

## ShadingRowInputs

No description available.

**Inherits from**: `BaseModel`

---

## ShadingRows

No description available.

**Inherits from**: `BaseModel`

---

## ShadingRowsEnd

No description available.

**Inherits from**: `BaseModel`

---

## Shading

No description available.

**Inherits from**: `BaseModel`

---

## VentilationInputItem

No description available.

**Inherits from**: `BaseModel`

---

## Ventilation

No description available.

**Inherits from**: `BaseModel`

---

## AddnlVentInputsRooms

No description available.

**Inherits from**: `BaseModel`

---

## AddnlVentInputsUnits

No description available.

**Inherits from**: `BaseModel`

---

## AddnlVentInputsDucts

No description available.

**Inherits from**: `BaseModel`

---

## AddnlVentRoomsInputBlockRooms

No description available.

**Inherits from**: `BaseModel`

---

## AddnlVentRoomsInputBlockUnits

No description available.

**Inherits from**: `BaseModel`

---

## AddnlVentRoomsInputBlockDucts

No description available.

**Inherits from**: `BaseModel`

---

## AddnlVent

No description available.

**Inherits from**: `BaseModel`

---

## HeatingDemand

No description available.

**Inherits from**: `BaseModel`

---

## HeatingPeakLoad

No description available.

**Inherits from**: `BaseModel`

---

## CoolingDemand

No description available.

**Inherits from**: `BaseModel`

---

## CoolingPeakLoad

No description available.

**Inherits from**: `BaseModel`

---

## SummVentInputItem

No description available.

**Inherits from**: `BaseModel`

---

## SummVentPhppResult

The cell with PHPP's own result, in 'column' of the row that has the label.

**Inherits from**: `BaseModel`

---

## SummVentWindowInputItem

A window air change rate. An empty PHPP links the input to 'phpp_result', or holds 0 if there is none.

**Inherits from**: `BaseModel`

---

## ColSummVent

No description available.

**Inherits from**: `BaseModel`

---

## SummVent

No description available.

**Inherits from**: `BaseModel`

---

## SupplyAirCoolingUnits

No description available.

**Inherits from**: `BaseModel`

---

## RecirculationAirCoolingUnits

No description available.

**Inherits from**: `BaseModel`

---

## DehumidificationCoolingUnits

No description available.

**Inherits from**: `BaseModel`

---

## PanelCoolingUnits

No description available.

**Inherits from**: `BaseModel`

---

## CoolingUnits

No description available.

**Inherits from**: `BaseModel`

---

## DhwRecircPipingInputRows

No description available.

**Inherits from**: `BaseModel`

---

## DhwRecircPiping

No description available.

**Inherits from**: `BaseModel`

---

## DhwBranchPipingInputRows

No description available.

**Inherits from**: `BaseModel`

---

## DhwBranchPiping

No description available.

**Inherits from**: `BaseModel`

---

## DhwTankInputOptions

No description available.

**Inherits from**: `BaseModel`

---

## DhwTankInputColumns

No description available.

**Inherits from**: `BaseModel`

---

## DhwTankInputRows

No description available.

**Inherits from**: `BaseModel`

---

## DhwTanks

No description available.

**Inherits from**: `BaseModel`

---

## Dhw

No description available.

**Inherits from**: `BaseModel`

---

## RangesSolarDhw

No description available.

**Inherits from**: `BaseModel`

---

## SolarDhw

No description available.

**Inherits from**: `BaseModel`

---

## ColsSolarPV

No description available.

**Inherits from**: `BaseModel`

---

## RowsSolarPV

No description available.

**Inherits from**: `BaseModel`

---

## SolarPv

No description available.

**Inherits from**: `BaseModel`

---

## ElectricityInputColumns

No description available.

**Inherits from**: `BaseModel`

---

## ElectricityInputRow

No description available.

**Inherits from**: `BaseModel`

---

## ElectricityDryerInputRow

The clothes dryer rows. A gas dryer enters its gas use on a row of its own.

**Inherits from**: `ElectricityInputRow`

---

## ElectricityInputRows

No description available.

**Inherits from**: `BaseModel`

---

## ElectricityRowSpan

No description available.

**Inherits from**: `BaseModel`

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `rows` | — | Every worksheet row in the span, inclusive of both ends. |

---

## ElectricityOtherDevices

PHPP's 'Other devices' block.

**Inherits from**: `BaseModel`

---

## ElectricitySIInputs

Inputs that an IP edition calculates from its SI worksheet and not from the visible one.

**Inherits from**: `BaseModel`

---

## Electricity

No description available.

**Inherits from**: `BaseModel`

---

## ColUseNonRes

No description available.

**Inherits from**: `BaseModel`

---

## UseNonRes

No description available.

**Inherits from**: `BaseModel`

---

## InputsLightingRowsElecNonRes

No description available.

**Inherits from**: `BaseModel`

---

## LightingRowsElecNonRes

No description available.

**Inherits from**: `BaseModel`

---

## ElecNonRes

No description available.

**Inherits from**: `BaseModel`

---

## ColIhgNonRes

No description available.

**Inherits from**: `BaseModel`

---

## IhgNonRes

No description available.

**Inherits from**: `BaseModel`

---

## ColAuxElec

No description available.

**Inherits from**: `BaseModel`

---

## AuxElec

No description available.

**Inherits from**: `BaseModel`

---

## PerColumns

No description available.

**Inherits from**: `BaseModel`

---

## PerAddresses

No description available.

**Inherits from**: `BaseModel`

---

## PerDataBlock

No description available.

**Inherits from**: `BaseModel`

---

## PerNamedRanges

No description available.

**Inherits from**: `BaseModel`

---

## PerHeatingTypesBlock

No description available.

**Inherits from**: `BaseModel`

---

## Per

No description available.

**Inherits from**: `BaseModel`

---

## ColHp

No description available.

**Inherits from**: `BaseModel`

---

## Hp

No description available.

**Inherits from**: `BaseModel`

---

## ColBoiler

No description available.

**Inherits from**: `BaseModel`

---

## Boiler

No description available.

**Inherits from**: `BaseModel`

---

## DataVersion

No description available.

**Inherits from**: `BaseModel`

---

## Data

No description available.

**Inherits from**: `BaseModel`

---

## OverviewBasicData

No description available.

**Inherits from**: `BaseModel`

---

## OverviewBuildingEnvelope

No description available.

**Inherits from**: `BaseModel`

---

## OverviewVentilation

No description available.

**Inherits from**: `BaseModel`

---

## Overview

No description available.

**Inherits from**: `BaseModel`

---

## EasyPh

No description available.

**Inherits from**: `BaseModel`

---

## PhppShape

No description available.

**Inherits from**: `BaseModel`

---
