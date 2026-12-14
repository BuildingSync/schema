# Add BETTER Measures to MeasureName

## Overview

Add four `MeasureName` enumerations so that measures recommended by the Building Efficiency Targeting Tool for Energy Retrofits (BETTER) can be recorded in BuildingSync without falling back to `Other`:

- `Increase cooling setpoints` in `BuildingAutomationSystems`
- `Decrease heating setpoints` in `BuildingAutomationSystems`
- `Increase window insulation` in `BuildingEnvelopeModifications`
- `Optimize hydronic heating` in `ChilledWaterHotWaterAndSteamDistributionSystems`

## Justification

BETTER (developed by Lawrence Berkeley National Laboratory with DOE) accepts building input as BuildingSync. It organizes its recommendations in three levels: 16 top-level recommendations (e.g. `Increase Cooling Setpoints`, `Decrease Infiltration`), BuildingSync technology categories, and measures named after BuildingSync `MeasureName` values. Mapping BETTER's measure list against the current schema:

- 76 BETTER measure/category pairs in total (some measures, such as `Clean and/or repair`, appear in more than one category).
- 68 match an existing `MeasureName` (64 exactly, 4 differing only in case or spacing, e.g. `Install cool / green roof`).
- 6 have an equivalent, combined, split or near value (e.g. BETTER's `Add window panels (i.e., secondary glazing systems or storm windows)` maps to `Add secondary window systems/attachments`; BETTER's separate AC and heating ground-source heat pump measures both map to `Replace AC and heating units with ground coupled heat pump systems`; `Retrofit with CFLs, T-5, T-8` splits into three BuildingSync values).
- 2 have no counterpart: `Increase window insulation` and `Optimize Hydronic Heating`.

Of the top-level recommendations, most map to one or more technology categories through BETTER's measures. `Increase Cooling Setpoints` and `Decrease Heating Setpoints` have no measure in BETTER and no counterpart in BuildingSync, so they are included here as well.

**Increase cooling setpoints and decrease heating setpoints.** BETTER recommends raising the occupied and unoccupied cooling setpoints when a building starts cooling at a lower outdoor temperature than comparable buildings, and lowering the heating setpoints when its heating setpoint is higher than that of comparable buildings. BuildingSync can record the setpoints themselves (`SetpointTemperatureCooling`, `SetpointTemperatureHeating`) but has no measure for changing them. The nearest value, `Upgrade operating protocols, calibration, and/or sequencing`, covers any controls change and does not say what changed.

**Increase window insulation.** BuildingSync has `Increase wall insulation`, `Increase ceiling insulation`, `Increase roof insulation` and `Increase floor insulation`, but no window counterpart. The existing window measures name a specific technology (`Add window films`, `Add secondary window systems/attachments`, `Replace glazing`, `Replace windows`). BETTER lists those separately and uses `Increase window insulation` for the general recommendation to lower window U-factor before a technology is chosen.

**Optimize hydronic heating.** Improving how an existing hot water (hydronic) heating distribution system is operated and tuned, for example balancing, supply temperature reset, and pump and valve control. Existing values in `ChilledWaterHotWaterAndSteamDistributionSystems` cover equipment replacement (`Replace with higher efficiency pump`, `Replace with variable speed pump`) or generic operations (`Upgrade operating protocols, calibration, and/or sequencing`), not hydronic heating optimization as a measure.

Today these four can only be written as `MeasureName` `Other` with a `CustomMeasureName`. That validates, and use-case Schematron rules accept it, but consuming tools (SEED, CTS reporting, BETTER itself on round-trip) cannot recognize the measure from free text.

## Implementation

Non-breaking (MINOR): new enumeration values only; existing documents remain valid.

Add the following enumerations to `auc:Measure/auc:TechnologyCategories/auc:TechnologyCategory/auc:<Category>/auc:MeasureName`, in sentence case consistent with existing values:

| Category                                          | New enumeration              | Insert after                        |
| ------------------------------------------------- | ---------------------------- | ----------------------------------- |
| `BuildingAutomationSystems`                       | `Increase cooling setpoints` | `Convert pneumatic controls to DDC` |
| `BuildingAutomationSystems`                       | `Decrease heating setpoints` | `Increase cooling setpoints`        |
| `BuildingEnvelopeModifications`                   | `Increase window insulation` | `Install shading automation system` |
| `ChilledWaterHotWaterAndSteamDistributionSystems` | `Optimize hydronic heating`  | `Install leak detection system`     |

The categories follow BETTER's own assignment for `Increase window insulation` and `Optimize hydronic heating`. BETTER does not assign either setpoint recommendation to a technology category; `BuildingAutomationSystems` is proposed for both because a setpoint change is a controls measure, alongside `Add or upgrade controls`.

Downstream impact (additive only; no XPath changes):

- SEED: picks up the new values when it adds the per-version `enumerations` JSON for the release that includes them.
- BuildingSync-asset-extractor: the CTS measure table (`cts/energy_and_water_conservation_measures.py`) does not list the new values, so they are not counted in CTS output until added there (optional follow-up).
- use-cases: existing Schematron rules check that `MeasureName` is present and that `Other` has a `CustomMeasureName`; none test specific values, so no change is needed.
- BOSS and buildingsync-measures-gem: do not read `MeasureName`; no change.

## References

- BETTER: https://better.lbl.gov
- Previous measure additions: [Add new fenestration system measures](../2024/Add%20new%20fenestration%20system%20measures.md) ([#490](https://github.com/BuildingSync/schema/issues/490))
