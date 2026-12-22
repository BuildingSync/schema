# Add Design Operating Conditions to Equipment

## Overview

This proposal adds an optional, reusable `auc:DesignConditions` element to ten asset types: cooling, heating and condenser plants, cooling and heating sources, deliveries, heat recovery systems, pump systems, domestic hot water systems and refrigeration systems. It records the design operating points that equipment schedules give, which BuildingSync cannot hold today:

- the mode of the design point (cooling, heating, dehumidification, reheat or heat recovery), with the total and sensible capacity at that point;
- the outdoor conditions the equipment was selected for, such as a 95 °F design ambient or a cooling tower's design wet bulb, and the indoor conditions around it, such as the store conditions for refrigerated cases;
- for each air stream through the equipment, the entering and leaving dry-bulb and wet-bulb temperatures, airflow and pressure drop;
- for each fluid stream, such as the evaporator and condenser water of a chiller or the two sides of a heat exchanger, the fluid and glycol concentration, flow, entering and leaving temperatures and pressure drop.

It also adds `auc:PumpDesignHead` to `auc:PumpSystemType`.

The change is non-breaking: every new element is optional.

## Justification

BuildingSync records rated values: capacity and efficiency at standard rating conditions. Equipment schedules give the design point instead, the conditions each piece of equipment was selected for: entering and leaving air and water temperatures, flows, pressure drops and pump head. These are the values a modeler sizes and calibrates with, and the values a commissioning agent or an auditor checks the equipment against. Today BuildingSync holds only scattered pieces of them: entering and leaving water temperatures for boilers, a chilled water supply temperature for chillers, a design ambient temperature for air-cooled condensers, and sensible capacity as a ratio at rated conditions. Pump schedules give flow and head, but BuildingSync has flow, efficiency and power without head.

We reviewed the equipment schedules in the construction drawings of a large retail store and an office building. Of their 1,345 distinct schedule columns, 117 are design conditions, and this proposal covers 86 of them:

| On the drawings                                                                                                    | Columns | BuildingSync today                                                    |
| ------------------------------------------------------------------------------------------------------------------ | ------- | --------------------------------------------------------------------- |
| Coil entering and leaving air temperatures, dry and wet bulb                                                       | 36      | None                                                                  |
| Coil and heat exchanger fluid: flow, entering and leaving temperatures, pressure drop, glycol                      | 28      | Boiler entering and leaving water temperatures and flow limits only   |
| Capacity at the design point: total, sensible, second design points and reheat                                     | 12      | Rated capacity; sensible capacity only as a ratio at rated conditions |
| Outdoor conditions the equipment was selected for, such as the design ambient and a heat pump's rating temperature | 7       | Design ambient for air-cooled condensers only                         |
| Coil air pressure drop                                                                                             | 1       | None                                                                  |
| Pump head                                                                                                          | 2       | None                                                                  |
| **Total**                                                                                                          | **86**  |                                                                       |

The other 31 columns are left out: the site elevation that equipment was selected for, which belongs to the site rather than to each asset; coil rows, fins, face area and face velocity; heat exchanger passes, fouling allowances and type; moisture removal; water heater recovery rates; and the arrangement of heat recovery coils, which `auc:HeatRecoverySystem` already describes.

Public drawing sets give the same data on central plants and refrigeration. On the chiller, cooling tower, boiler and pump schedules of a university chiller plant and of a school's boiler and chiller plant, 16 of 93 columns are design conditions: water flows, entering and leaving temperatures, pressure drops, fluid, capacity at design conditions, the cooling tower's design wet bulb and pump head. On the refrigeration schedules of a supercenter, a school kitchen and a university food stores freezer, 8 of 108 columns are design conditions: the outdoor and indoor design temperatures and humidity that cases and condensing units are rated at, and the water flow and fluid of a heat reclaim coil (see References).

One structure serves all of these assets, so the same quantity has the same name on a coil, a chiller and a heat exchanger. Each design point can repeat, because many schedules give two, such as a cooling and a dehumidification point, and each air and fluid stream can repeat, because a chiller has two fluid streams and an energy recovery ventilator has two air streams.

## Implementation

Add the following global element after `auc:CapacityUnits`. The numeric elements carry the existing `auc:Source` attribute. Units follow the nearest existing elements: air pressure drop in pascals, like `DesignStaticPressure` and `StaticPressureInstalled`, and fluid pressure drop and pump head in feet of water, as pump schedules give them.

```xml
<xs:element name="DesignConditions">
  <xs:annotation>
    <xs:documentation>Design operating conditions of the asset, as listed on its equipment schedule: the entering and leaving air and fluid conditions, flow rates, pressure drops and capacities that the asset was selected for. Ratings at standard rating conditions, such as Capacity and the efficiency ratings, are recorded elsewhere.</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:sequence>
      <xs:element name="DesignCondition" maxOccurs="unbounded">
        <xs:annotation>
          <xs:documentation>One design operating point of the asset, such as its cooling or heating design point.</xs:documentation>
        </xs:annotation>
        <xs:complexType>
          <xs:sequence>
            <xs:element name="DesignConditionMode" minOccurs="0">
              <xs:annotation>
                <xs:documentation>Operating mode that the design point applies to.</xs:documentation>
              </xs:annotation>
              <xs:simpleType>
                <xs:restriction base="xs:string">
                  <xs:enumeration value="Cooling"/>
                  <xs:enumeration value="Heating"/>
                  <xs:enumeration value="Dehumidification"/>
                  <xs:enumeration value="Reheat"/>
                  <xs:enumeration value="Heat recovery"/>
                  <xs:enumeration value="Other"/>
                  <xs:enumeration value="Unknown"/>
                </xs:restriction>
              </xs:simpleType>
            </xs:element>
            <xs:element name="DesignTotalCapacity" minOccurs="0">
              <xs:annotation>
                <xs:documentation>Total capacity of the asset at the design point. Units are given by Capacity Units.</xs:documentation>
              </xs:annotation>
              <xs:complexType>
                <xs:simpleContent>
                  <xs:extension base="xs:decimal">
                    <xs:attribute ref="auc:Source"/>
                  </xs:extension>
                </xs:simpleContent>
              </xs:complexType>
            </xs:element>
            <xs:element name="DesignSensibleCapacity" minOccurs="0">
              <xs:annotation>
                <xs:documentation>Sensible capacity of the asset at the design point. Units are given by Capacity Units.</xs:documentation>
              </xs:annotation>
              <xs:complexType>
                <xs:simpleContent>
                  <xs:extension base="xs:decimal">
                    <xs:attribute ref="auc:Source"/>
                  </xs:extension>
                </xs:simpleContent>
              </xs:complexType>
            </xs:element>
            <xs:element ref="auc:CapacityUnits" minOccurs="0"/>
            <xs:element name="DesignOutdoorDryBulbTemperature" minOccurs="0">
              <xs:annotation>
                <xs:documentation>Outdoor dry-bulb temperature that the design point is based on, such as the design ambient temperature of packaged or split equipment, or the outdoor temperature at which a heat pump's heating capacity is given. (°F)</xs:documentation>
              </xs:annotation>
              <xs:complexType>
                <xs:simpleContent>
                  <xs:extension base="xs:decimal">
                    <xs:attribute ref="auc:Source"/>
                  </xs:extension>
                </xs:simpleContent>
              </xs:complexType>
            </xs:element>
            <xs:element name="DesignOutdoorWetBulbTemperature" minOccurs="0">
              <xs:annotation>
                <xs:documentation>Outdoor wet-bulb temperature that the design point is based on, such as the design wet bulb of a cooling tower. (°F)</xs:documentation>
              </xs:annotation>
              <xs:complexType>
                <xs:simpleContent>
                  <xs:extension base="xs:decimal">
                    <xs:attribute ref="auc:Source"/>
                  </xs:extension>
                </xs:simpleContent>
              </xs:complexType>
            </xs:element>
            <xs:element name="DesignIndoorDryBulbTemperature" minOccurs="0">
              <xs:annotation>
                <xs:documentation>Indoor dry-bulb temperature around the asset that the design point is based on, such as the store temperature for refrigerated display cases. (°F)</xs:documentation>
              </xs:annotation>
              <xs:complexType>
                <xs:simpleContent>
                  <xs:extension base="xs:decimal">
                    <xs:attribute ref="auc:Source"/>
                  </xs:extension>
                </xs:simpleContent>
              </xs:complexType>
            </xs:element>
            <xs:element name="DesignIndoorRelativeHumidity" minOccurs="0">
              <xs:annotation>
                <xs:documentation>Indoor relative humidity around the asset that the design point is based on. (0-100) (%)</xs:documentation>
              </xs:annotation>
              <xs:complexType>
                <xs:simpleContent>
                  <xs:extension base="xs:decimal">
                    <xs:attribute ref="auc:Source"/>
                  </xs:extension>
                </xs:simpleContent>
              </xs:complexType>
            </xs:element>
            <xs:element name="DesignAirStreams" minOccurs="0">
              <xs:annotation>
                <xs:documentation>Air conditions at the design point, for each air stream through the asset.</xs:documentation>
              </xs:annotation>
              <xs:complexType>
                <xs:sequence>
                  <xs:element name="DesignAirStream" maxOccurs="unbounded">
                    <xs:annotation>
                      <xs:documentation>Conditions of one air stream through the asset.</xs:documentation>
                    </xs:annotation>
                    <xs:complexType>
                      <xs:sequence>
                        <xs:element name="AirStreamType" minOccurs="0">
                          <xs:annotation>
                            <xs:documentation>Air stream that the conditions apply to, named as in Fan Application. For a coil, the air passing through it is the supply air.</xs:documentation>
                          </xs:annotation>
                          <xs:simpleType>
                            <xs:restriction base="xs:string">
                              <xs:enumeration value="Supply"/>
                              <xs:enumeration value="Return"/>
                              <xs:enumeration value="Exhaust"/>
                              <xs:enumeration value="Other"/>
                              <xs:enumeration value="Unknown"/>
                            </xs:restriction>
                          </xs:simpleType>
                        </xs:element>
                        <xs:element name="EnteringAirDryBulbTemperature" minOccurs="0">
                          <xs:annotation>
                            <xs:documentation>Dry-bulb temperature of the air entering the asset. (°F)</xs:documentation>
                          </xs:annotation>
                          <xs:complexType>
                            <xs:simpleContent>
                              <xs:extension base="xs:decimal">
                                <xs:attribute ref="auc:Source"/>
                              </xs:extension>
                            </xs:simpleContent>
                          </xs:complexType>
                        </xs:element>
                        <xs:element name="EnteringAirWetBulbTemperature" minOccurs="0">
                          <xs:annotation>
                            <xs:documentation>Wet-bulb temperature of the air entering the asset. (°F)</xs:documentation>
                          </xs:annotation>
                          <xs:complexType>
                            <xs:simpleContent>
                              <xs:extension base="xs:decimal">
                                <xs:attribute ref="auc:Source"/>
                              </xs:extension>
                            </xs:simpleContent>
                          </xs:complexType>
                        </xs:element>
                        <xs:element name="LeavingAirDryBulbTemperature" minOccurs="0">
                          <xs:annotation>
                            <xs:documentation>Dry-bulb temperature of the air leaving the asset. (°F)</xs:documentation>
                          </xs:annotation>
                          <xs:complexType>
                            <xs:simpleContent>
                              <xs:extension base="xs:decimal">
                                <xs:attribute ref="auc:Source"/>
                              </xs:extension>
                            </xs:simpleContent>
                          </xs:complexType>
                        </xs:element>
                        <xs:element name="LeavingAirWetBulbTemperature" minOccurs="0">
                          <xs:annotation>
                            <xs:documentation>Wet-bulb temperature of the air leaving the asset. (°F)</xs:documentation>
                          </xs:annotation>
                          <xs:complexType>
                            <xs:simpleContent>
                              <xs:extension base="xs:decimal">
                                <xs:attribute ref="auc:Source"/>
                              </xs:extension>
                            </xs:simpleContent>
                          </xs:complexType>
                        </xs:element>
                        <xs:element name="DesignAirFlowRate" minOccurs="0">
                          <xs:annotation>
                            <xs:documentation>Airflow rate through the asset at the design point. (cfm)</xs:documentation>
                          </xs:annotation>
                          <xs:complexType>
                            <xs:simpleContent>
                              <xs:extension base="xs:decimal">
                                <xs:attribute ref="auc:Source"/>
                              </xs:extension>
                            </xs:simpleContent>
                          </xs:complexType>
                        </xs:element>
                        <xs:element name="AirPressureDrop" minOccurs="0">
                          <xs:annotation>
                            <xs:documentation>Air pressure drop through the asset at the design point. (Pa)</xs:documentation>
                          </xs:annotation>
                          <xs:complexType>
                            <xs:simpleContent>
                              <xs:extension base="xs:decimal">
                                <xs:attribute ref="auc:Source"/>
                              </xs:extension>
                            </xs:simpleContent>
                          </xs:complexType>
                        </xs:element>
                      </xs:sequence>
                    </xs:complexType>
                  </xs:element>
                </xs:sequence>
              </xs:complexType>
            </xs:element>
            <xs:element name="DesignFluidStreams" minOccurs="0">
              <xs:annotation>
                <xs:documentation>Fluid conditions at the design point, for each fluid stream through the asset, such as chilled water, hot water, condenser water or glycol.</xs:documentation>
              </xs:annotation>
              <xs:complexType>
                <xs:sequence>
                  <xs:element name="DesignFluidStream" maxOccurs="unbounded">
                    <xs:annotation>
                      <xs:documentation>Conditions of one fluid stream through the asset.</xs:documentation>
                    </xs:annotation>
                    <xs:complexType>
                      <xs:sequence>
                        <xs:element name="FluidStreamSide" minOccurs="0">
                          <xs:annotation>
                            <xs:documentation>Side of the asset that the fluid stream passes through, for assets with more than one, such as the evaporator and condenser of a chiller, or the source and load sides of a heat exchanger.</xs:documentation>
                          </xs:annotation>
                          <xs:simpleType>
                            <xs:restriction base="xs:string">
                              <xs:enumeration value="Evaporator"/>
                              <xs:enumeration value="Condenser"/>
                              <xs:enumeration value="Source"/>
                              <xs:enumeration value="Load"/>
                              <xs:enumeration value="Other"/>
                              <xs:enumeration value="Unknown"/>
                            </xs:restriction>
                          </xs:simpleType>
                        </xs:element>
                        <xs:element name="HeatTransferMedium" minOccurs="0">
                          <xs:annotation>
                            <xs:documentation>Medium in the fluid stream. Glycol is a glycol solution whose type the schedule does not give.</xs:documentation>
                          </xs:annotation>
                          <xs:simpleType>
                            <xs:restriction base="xs:string">
                              <xs:enumeration value="Water"/>
                              <xs:enumeration value="Propylene glycol"/>
                              <xs:enumeration value="Ethylene glycol"/>
                              <xs:enumeration value="Glycol"/>
                              <xs:enumeration value="Steam"/>
                              <xs:enumeration value="Refrigerant"/>
                              <xs:enumeration value="Other"/>
                              <xs:enumeration value="Unknown"/>
                            </xs:restriction>
                          </xs:simpleType>
                        </xs:element>
                        <xs:element name="GlycolConcentration" minOccurs="0">
                          <xs:annotation>
                            <xs:documentation>Concentration of glycol in the fluid, by volume. (0-100) (%)</xs:documentation>
                          </xs:annotation>
                          <xs:complexType>
                            <xs:simpleContent>
                              <xs:extension base="xs:decimal">
                                <xs:attribute ref="auc:Source"/>
                              </xs:extension>
                            </xs:simpleContent>
                          </xs:complexType>
                        </xs:element>
                        <xs:element name="FluidFlowRate" minOccurs="0">
                          <xs:annotation>
                            <xs:documentation>Flow rate of the fluid through the asset at the design point. (gpm)</xs:documentation>
                          </xs:annotation>
                          <xs:complexType>
                            <xs:simpleContent>
                              <xs:extension base="xs:decimal">
                                <xs:attribute ref="auc:Source"/>
                              </xs:extension>
                            </xs:simpleContent>
                          </xs:complexType>
                        </xs:element>
                        <xs:element name="EnteringFluidTemperature" minOccurs="0">
                          <xs:annotation>
                            <xs:documentation>Temperature of the fluid entering the asset. (°F)</xs:documentation>
                          </xs:annotation>
                          <xs:complexType>
                            <xs:simpleContent>
                              <xs:extension base="xs:decimal">
                                <xs:attribute ref="auc:Source"/>
                              </xs:extension>
                            </xs:simpleContent>
                          </xs:complexType>
                        </xs:element>
                        <xs:element name="LeavingFluidTemperature" minOccurs="0">
                          <xs:annotation>
                            <xs:documentation>Temperature of the fluid leaving the asset. (°F)</xs:documentation>
                          </xs:annotation>
                          <xs:complexType>
                            <xs:simpleContent>
                              <xs:extension base="xs:decimal">
                                <xs:attribute ref="auc:Source"/>
                              </xs:extension>
                            </xs:simpleContent>
                          </xs:complexType>
                        </xs:element>
                        <xs:element name="FluidPressureDrop" minOccurs="0">
                          <xs:annotation>
                            <xs:documentation>Pressure drop of the fluid through the asset at the design point. (ft H2O)</xs:documentation>
                          </xs:annotation>
                          <xs:complexType>
                            <xs:simpleContent>
                              <xs:extension base="xs:decimal">
                                <xs:attribute ref="auc:Source"/>
                              </xs:extension>
                            </xs:simpleContent>
                          </xs:complexType>
                        </xs:element>
                      </xs:sequence>
                    </xs:complexType>
                  </xs:element>
                </xs:sequence>
              </xs:complexType>
            </xs:element>
          </xs:sequence>
        </xs:complexType>
      </xs:element>
    </xs:sequence>
  </xs:complexType>
</xs:element>
```

In each of the following ten `xs:complexType`s and elements, insert this reference directly after `auc:ElectricalCharacteristics`:

```xml
<xs:element ref="auc:DesignConditions" minOccurs="0"/>
```

- `auc:CoolingPlantType`
- `auc:HeatingPlantType`
- `auc:CondenserPlantType`
- `auc:CoolingSource`
- `auc:HeatingSource`
- `auc:Delivery`
- `auc:HeatRecoverySystemType`
- `auc:PumpSystemType`
- `auc:DomesticHotWaterSystemType`
- `auc:RefrigerationSystemType`

In `auc:PumpSystemType`, add this element after `PumpInstalledFlowRate`:

```xml
<xs:element name="PumpDesignHead" minOccurs="0">
  <xs:annotation>
    <xs:documentation>Total head of the pump at its design flow rate, as listed on its schedule. The design flow rate is given in Design Conditions. (ft H2O)</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
```

Unchanged: `BoilerEWT`, `BoilerLWT`, `HotWaterBoilerMinimumFlowRate`, `HotWaterBoilerMaximumFlowRate`, `ChilledWaterSupplyTemperature`, `CondenserWaterTemperature`, `CondensingTemperature`, `DesignAmbientTemperature`, `DesignTemperatureDifference`, `RatedCoolingSensibleHeatRatio` and the pump flow rates. They stay valid, and where a file gives both, the values should agree. Loop-level supply and return temperatures are the subject of a separate draft, the 2025 proposal [Add Loop elements](https://github.com/BuildingSync/schema/blob/feat/add-loop/proposals/2025/Add%20Loop.md); this proposal covers equipment.

The pull request adds an example file with the new elements on all ten asset types, including the fragment below (synthetic values): a chiller with its evaporator and condenser water.

```xml
<auc:CoolingPlant ID="CoolingPlant-CH-1">
  <auc:Chiller>
    <auc:ChillerType>Vapor compression</auc:ChillerType>
    <auc:ChillerCompressorType>Screw</auc:ChillerCompressorType>
    <auc:CondenserPlantIDs>
      <auc:CondenserPlantID IDref="CondenserPlant-CT-1"/>
    </auc:CondenserPlantIDs>
  </auc:Chiller>
  <auc:EquipmentID>CH-1</auc:EquipmentID>
  <auc:DesignConditions>
    <auc:DesignCondition>
      <auc:DesignConditionMode>Cooling</auc:DesignConditionMode>
      <auc:DesignTotalCapacity auc:Source="Drawings">200</auc:DesignTotalCapacity>
      <auc:CapacityUnits>Cooling ton</auc:CapacityUnits>
      <auc:DesignFluidStreams>
        <auc:DesignFluidStream>
          <auc:FluidStreamSide>Evaporator</auc:FluidStreamSide>
          <auc:HeatTransferMedium>Water</auc:HeatTransferMedium>
          <auc:FluidFlowRate auc:Source="Drawings">400</auc:FluidFlowRate>
          <auc:EnteringFluidTemperature auc:Source="Drawings">56</auc:EnteringFluidTemperature>
          <auc:LeavingFluidTemperature auc:Source="Drawings">44</auc:LeavingFluidTemperature>
          <auc:FluidPressureDrop auc:Source="Drawings">15.2</auc:FluidPressureDrop>
        </auc:DesignFluidStream>
        <auc:DesignFluidStream>
          <auc:FluidStreamSide>Condenser</auc:FluidStreamSide>
          <auc:HeatTransferMedium>Water</auc:HeatTransferMedium>
          <auc:FluidFlowRate auc:Source="Drawings">600</auc:FluidFlowRate>
          <auc:EnteringFluidTemperature auc:Source="Drawings">85</auc:EnteringFluidTemperature>
          <auc:LeavingFluidTemperature auc:Source="Drawings">95</auc:LeavingFluidTemperature>
          <auc:FluidPressureDrop auc:Source="Drawings">18.4</auc:FluidPressureDrop>
        </auc:DesignFluidStream>
      </auc:DesignFluidStreams>
    </auc:DesignCondition>
  </auc:DesignConditions>
</auc:CoolingPlant>
```

### Breaking changes

None. Every new element is optional (`minOccurs="0"`), so all existing instance documents remain valid. This is a non-breaking (minor) change.

## References

- [Michigan State University, Bessey Hall chiller replacement drawings, project CP23031](https://ipf.msu.edu/sites/default/files/2023-10/CP23031_Drawings.pdf)
- [Massillon City Schools, East Elementary HVAC schedules, sheet M-501](https://mcgis.massillonohio.gov/archives/SitePlan/2023/Massillon%20City%20Schools/East%20side%20school/East%20Elem%20Drawings-%20July%20submission%20FINAL/Volume%202%20of%202/7%20-%20Mechanical/M-501%20-%20HVAC%20SCHEDULES.pdf)
- [City of Everett, Washington, supercenter refrigeration schedules in the public permit records](https://lfportal.everettwa.gov/WebLink/0/doc/1949476/Page176.aspx)
- [Lake Local Schools, new elementary school kitchen equipment bid drawings](https://www.lakeschools.org/Downloads/106986_Lake%20ES-%20Kitchen%20Equipment%20-%20Bid%20Drawings.pdf)
- [Michigan State University, Food Stores redundant refrigeration rack, project CP20901, addendum 1](https://ipf.msu.edu/documents/cp20901-food-stores-refrigerator-addendum-1)
- BuildingSync 2025 draft proposal [Add Loop elements](https://github.com/BuildingSync/schema/blob/feat/add-loop/proposals/2025/Add%20Loop.md)
