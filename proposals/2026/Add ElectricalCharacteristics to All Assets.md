# Add ElectricalCharacteristics to All Assets

## Overview

This proposal adds an optional `auc:ElectricalCharacteristics` element to all 35 asset `xs:complexType`s, directly after `auc:EquipmentID`. It holds the electrical data that equipment schedules and electrical connection schedules list for most units:

- rated voltage, phase count and frequency, often printed together as "460/3/60";
- minimum circuit ampacity (MCA) and maximum overcurrent protection (MOCP or MOPD);
- rated currents, such as compressor rated-load and locked-rotor amps, and fan, heater, defrost, lighting and anti-sweat heater amps, with current basis separate from the optional component label;
- rated input power (connected load);
- how motors are started or their speed controlled, and the type of disconnect;
- whether the asset is on backup power, and the panel and circuit that feed it.

Today BuildingSync records voltage only for lighting (`auc:InputVoltage`) and full-load amps only for motors (`auc:FullLoadAmps`).

The change is non-breaking: every new element is optional.

## Justification

Electrical data appears on almost every equipment schedule but has almost nowhere to go in BuildingSync. We reviewed the equipment schedules in the construction drawings of a large retail store and an office building: 24 of their 33 equipment table designs give a voltage, and the store has 19 electrical connection schedules listing each unit's panel, circuit and load. Of the 1,345 distinct schedule columns in the two sets, 110 are electrical:

| On the drawings                                                     | Columns | BuildingSync today                                                                   |
| ------------------------------------------------------------------- | ------- | ------------------------------------------------------------------------------------ |
| Voltage, phase and frequency, often combined as "460/3/60"          | 43      | Voltage for lighting only (`auc:InputVoltage`)                                       |
| Disconnect type                                                     | 16      | None                                                                                 |
| Motor starter type and variable-frequency drive                     | 16      | Speed control for pumps (`auc:PumpControlType`) and fans (`auc:FanControlType`) only |
| Minimum circuit ampacity and maximum overcurrent protection         | 13      | None                                                                                 |
| Rated currents: full-load, rated-load, heater, defrost and fan amps | 11      | Full-load amps for motors only (`auc:FullLoadAmps`)                                  |
| Connected load                                                      | 7       | Plug and process loads only                                                          |
| Connection to generator or emergency power                          | 4       | None                                                                                 |
| **Total**                                                           | **110** |                                                                                      |

Public drawing sets show the same data on other equipment. The chiller, cooling tower and pump schedules of a university chiller plant and of a school's boiler and chiller plant give volts, phase, frequency, MCA, MOP and unit power. The refrigeration schedules of a supercenter, a school kitchen's walk-in cooler and freezer, and a university freezer warehouse give voltages, compressor rated-load and locked-rotor amps, fan, lighting, anti-sweat and defrost heater amps, and maximum fuse size (see References).

These values matter most for electrification, to judge whether a building's circuits can serve new electric equipment such as heat pumps. They also support load and demand studies and asset records. Today they can only go in `auc:UserDefinedFields`, under names that differ from tool to tool.

The 2025 proposal [Add Optional Elements to All Assets](https://github.com/BuildingSync/schema/blob/develop-v2/proposals/2025/Add%20Optional%20Elements%20to%20All%20Assets.md), implemented in 2.7.0, set the precedent of adding the same optional elements to all 35 asset types.

## Implementation

Add the following global elements. The numeric elements carry the existing `auc:Source` attribute, so a value can be marked as taken from drawings.

```xml
<xs:element name="ElectricalCharacteristics">
  <xs:annotation>
    <xs:documentation>Electrical nameplate and connection data for the asset, as listed on its nameplate, equipment schedule or electrical connection schedule.</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:sequence>
      <xs:element ref="auc:RatedVoltage" minOccurs="0"/>
      <xs:element ref="auc:PhaseCount" minOccurs="0"/>
      <xs:element ref="auc:RatedFrequency" minOccurs="0"/>
      <xs:element ref="auc:MinimumCircuitAmpacity" minOccurs="0"/>
      <xs:element ref="auc:MaximumOvercurrentProtection" minOccurs="0"/>
      <xs:element ref="auc:RatedCurrents" minOccurs="0"/>
      <xs:element ref="auc:RatedInputPower" minOccurs="0"/>
      <xs:element ref="auc:RatedInputPowerUnits" minOccurs="0"/>
      <xs:element ref="auc:MotorControl" minOccurs="0"/>
      <xs:element ref="auc:DisconnectType" minOccurs="0"/>
      <xs:element ref="auc:BackupPowerConnected" minOccurs="0"/>
      <xs:element ref="auc:PanelCircuitReference" minOccurs="0"/>
    </xs:sequence>
  </xs:complexType>
</xs:element>
<xs:element name="RatedVoltage">
  <xs:annotation>
    <xs:documentation>Rated supply voltage of the asset, for example 460 for equipment scheduled as 460/3/60. For dual-voltage equipment, use the voltage of the circuit that serves it. (V)</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="PhaseCount">
  <xs:annotation>
    <xs:documentation>Number of phases of the electrical supply to the asset, for example 3 for equipment scheduled as 460/3/60.</xs:documentation>
  </xs:annotation>
  <xs:simpleType>
    <xs:restriction base="xs:string">
      <xs:enumeration value="1"/>
      <xs:enumeration value="3"/>
      <xs:enumeration value="Other"/>
      <xs:enumeration value="Unknown"/>
    </xs:restriction>
  </xs:simpleType>
</xs:element>
<xs:element name="RatedFrequency">
  <xs:annotation>
    <xs:documentation>Rated frequency of the electrical supply to the asset, usually 60 in North America. (Hz)</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="MinimumCircuitAmpacity">
  <xs:annotation>
    <xs:documentation>Minimum circuit ampacity (MCA) of the asset, the smallest current rating allowed for the conductors that supply it. (A)</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="MaximumOvercurrentProtection">
  <xs:annotation>
    <xs:documentation>Maximum overcurrent protection (MOCP or MOPD) of the asset, the largest fuse or circuit breaker allowed on the circuit that supplies it. (A)</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="RatedCurrents">
  <xs:annotation>
    <xs:documentation>Rated currents listed for the asset or its components, such as compressor rated-load amps, fan full-load amps, and heater or defrost amps.</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:sequence>
      <xs:element name="RatedCurrent" maxOccurs="unbounded">
        <xs:annotation>
          <xs:documentation>One rated current of the asset or one of its components.</xs:documentation>
        </xs:annotation>
        <xs:complexType>
          <xs:sequence>
            <xs:element ref="auc:RatedCurrentComponent" minOccurs="0"/>
            <xs:element ref="auc:RatedCurrentType" minOccurs="0"/>
            <xs:element ref="auc:RatedCurrentValue"/>
          </xs:sequence>
        </xs:complexType>
      </xs:element>
    </xs:sequence>
  </xs:complexType>
</xs:element>
<xs:element name="RatedCurrentComponent" type="xs:string">
  <xs:annotation>
    <xs:documentation>Component to which the rated current applies, identified by a component name or label, such as Compressor 1 or Fan motor.</xs:documentation>
  </xs:annotation>
</xs:element>
<xs:element name="RatedCurrentType">
  <xs:annotation>
    <xs:documentation>Basis of a rated current.</xs:documentation>
  </xs:annotation>
  <xs:simpleType>
    <xs:restriction base="xs:string">
      <xs:enumeration value="Full-load"/>
      <xs:enumeration value="Rated-load"/>
      <xs:enumeration value="Locked-rotor"/>
      <xs:enumeration value="Nameplate"/>
      <xs:enumeration value="Other"/>
      <xs:enumeration value="Unknown"/>
    </xs:restriction>
  </xs:simpleType>
</xs:element>
<xs:element name="RatedCurrentValue">
  <xs:annotation>
    <xs:documentation>Value of a rated current. (A)</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="RatedInputPower">
  <xs:annotation>
    <xs:documentation>Rated electrical input power of the asset, such as the connected load on an electrical connection schedule. Units are given by Rated Input Power Units.</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="RatedInputPowerUnits">
  <xs:annotation>
    <xs:documentation>Units for Rated Input Power.</xs:documentation>
  </xs:annotation>
  <xs:simpleType>
    <xs:restriction base="xs:string">
      <xs:enumeration value="W"/>
      <xs:enumeration value="kW"/>
      <xs:enumeration value="VA"/>
      <xs:enumeration value="kVA"/>
      <xs:enumeration value="Other"/>
      <xs:enumeration value="Unknown"/>
    </xs:restriction>
  </xs:simpleType>
</xs:element>
<xs:element name="MotorControl">
  <xs:annotation>
    <xs:documentation>How the motors of the asset are started or their speed controlled, as listed on equipment and electrical schedules. Pump systems also record speed control in Pump Control Type.</xs:documentation>
  </xs:annotation>
  <xs:simpleType>
    <xs:restriction base="xs:string">
      <xs:enumeration value="Across-the-line starter"/>
      <xs:enumeration value="Soft starter"/>
      <xs:enumeration value="Variable-frequency drive"/>
      <xs:enumeration value="Electronically commutated motor"/>
      <xs:enumeration value="Integral starter"/>
      <xs:enumeration value="Other"/>
      <xs:enumeration value="Unknown"/>
    </xs:restriction>
  </xs:simpleType>
</xs:element>
<xs:element name="DisconnectType">
  <xs:annotation>
    <xs:documentation>Type of disconnecting means for the asset, as listed on equipment and electrical schedules.</xs:documentation>
  </xs:annotation>
  <xs:simpleType>
    <xs:restriction base="xs:string">
      <xs:enumeration value="Non-fused"/>
      <xs:enumeration value="Fused"/>
      <xs:enumeration value="Unit-mounted"/>
      <xs:enumeration value="Manual motor starter"/>
      <xs:enumeration value="Other"/>
      <xs:enumeration value="Unknown"/>
    </xs:restriction>
  </xs:simpleType>
</xs:element>
<xs:element name="BackupPowerConnected" type="xs:boolean">
  <xs:annotation>
    <xs:documentation>True if the asset is served by a backup power source, such as a generator or uninterruptible power supply.</xs:documentation>
  </xs:annotation>
</xs:element>
<xs:element name="PanelCircuitReference" type="xs:string">
  <xs:annotation>
    <xs:documentation>Panel and circuit numbers that supply the asset, as written on the drawings, for example "RP-1 1,3,5".</xs:documentation>
  </xs:annotation>
</xs:element>
```

In each of the following 35 `xs:complexType`s, insert this reference directly after `auc:EquipmentID`. If the ClassificationCodes proposal merges first, insert it after `auc:ClassificationCodes` instead.

```xml
<xs:element ref="auc:ElectricalCharacteristics" minOccurs="0"/>
```

- `auc:AirInfiltrationSystem`
- `auc:AntiSweatHeaters`
- `auc:CeilingSystemType`
- `auc:CondenserPlantType`
- `auc:ConveyanceSystemType`
- `auc:CookingSystemType`
- `auc:CoolingPlantType`
- `auc:CoolingSource`
- `auc:CriticalITSystemType`
- `auc:Delivery`
- `auc:DishwasherSystemType`
- `auc:DomesticHotWaterSystemType`
- `auc:DuctSystemType`
- `auc:ExteriorFloorSystemType`
- `auc:FanSystemType`
- `auc:FenestrationSystemType`
- `auc:FoundationSystemType`
- `auc:HVACSystemType`
- `auc:HeatRecoverySystemType`
- `auc:HeatingPlantType`
- `auc:HeatingSource`
- `auc:LaundrySystemType`
- `auc:LightingSystemType`
- `auc:MotorSystemType`
- `auc:OnsiteStorageTransmissionGenerationSystemType`
- `auc:OtherHVACSystemType`
- `auc:PlugElectricLoadType`
- `auc:PoolType`
- `auc:ProcessGasElectricLoadType`
- `auc:PumpSystemType`
- `auc:RefrigerationSystemType`
- `auc:RoofSystemType`
- `auc:WallSystemType`
- `auc:WaterInfiltrationSystem`
- `auc:WaterUseType`

Unchanged: `auc:InputVoltage`, `auc:FullLoadAmps`, `auc:PumpControlType` and `auc:FanControlType`. Not included: panels, transformers and circuits as objects of their own, which would be a larger change. `auc:PanelCircuitReference` holds the panel and circuit as text.

The pull request adds an example file with the new elements, including the fragments below (synthetic values).

```xml
<auc:HVACSystem ID="HVACSystem-RTU-1">
  <auc:EquipmentID>RTU-1</auc:EquipmentID>
  <auc:ElectricalCharacteristics>
    <auc:RatedVoltage auc:Source="Drawings">460</auc:RatedVoltage>
    <auc:PhaseCount>3</auc:PhaseCount>
    <auc:RatedFrequency>60</auc:RatedFrequency>
    <auc:MinimumCircuitAmpacity auc:Source="Drawings">38</auc:MinimumCircuitAmpacity>
    <auc:MaximumOvercurrentProtection auc:Source="Drawings">50</auc:MaximumOvercurrentProtection>
    <auc:RatedCurrents>
      <auc:RatedCurrent>
        <auc:RatedCurrentComponent>Compressor 1</auc:RatedCurrentComponent>
        <auc:RatedCurrentType>Rated-load</auc:RatedCurrentType>
        <auc:RatedCurrentValue>14.7</auc:RatedCurrentValue>
      </auc:RatedCurrent>
      <auc:RatedCurrent>
        <auc:RatedCurrentComponent>Compressor 2</auc:RatedCurrentComponent>
        <auc:RatedCurrentType>Rated-load</auc:RatedCurrentType>
        <auc:RatedCurrentValue>14.7</auc:RatedCurrentValue>
      </auc:RatedCurrent>
      <auc:RatedCurrent>
        <auc:RatedCurrentComponent>Compressor 1</auc:RatedCurrentComponent>
        <auc:RatedCurrentType>Locked-rotor</auc:RatedCurrentType>
        <auc:RatedCurrentValue>74</auc:RatedCurrentValue>
      </auc:RatedCurrent>
      <auc:RatedCurrent>
        <auc:RatedCurrentComponent>Fan motor</auc:RatedCurrentComponent>
        <auc:RatedCurrentType>Full-load</auc:RatedCurrentType>
        <auc:RatedCurrentValue>3.1</auc:RatedCurrentValue>
      </auc:RatedCurrent>
    </auc:RatedCurrents>
    <auc:MotorControl>Variable-frequency drive</auc:MotorControl>
    <auc:DisconnectType>Unit-mounted</auc:DisconnectType>
    <auc:BackupPowerConnected>false</auc:BackupPowerConnected>
    <auc:PanelCircuitReference>RP-1 1,3,5</auc:PanelCircuitReference>
  </auc:ElectricalCharacteristics>
</auc:HVACSystem>
```

```xml
<auc:RefrigerationSystem ID="RefrigerationSystem-CU-F01">
  <auc:RefrigerationSystemCategory>
    <auc:CentralRefrigerationSystem>
      <auc:Refrigerant>R404a</auc:Refrigerant>
    </auc:CentralRefrigerationSystem>
  </auc:RefrigerationSystemCategory>
  <auc:EquipmentID>CU-F01</auc:EquipmentID>
  <auc:ElectricalCharacteristics>
    <auc:RatedVoltage auc:Source="Drawings">208</auc:RatedVoltage>
    <auc:PhaseCount>3</auc:PhaseCount>
    <auc:RatedFrequency>60</auc:RatedFrequency>
    <auc:MaximumOvercurrentProtection auc:Source="Drawings">30</auc:MaximumOvercurrentProtection>
    <auc:RatedCurrents>
      <auc:RatedCurrent>
        <auc:RatedCurrentComponent>Compressor 1</auc:RatedCurrentComponent>
        <auc:RatedCurrentType>Rated-load</auc:RatedCurrentType>
        <auc:RatedCurrentValue>12.8</auc:RatedCurrentValue>
      </auc:RatedCurrent>
      <auc:RatedCurrent>
        <auc:RatedCurrentComponent>Compressor 1</auc:RatedCurrentComponent>
        <auc:RatedCurrentType>Locked-rotor</auc:RatedCurrentType>
        <auc:RatedCurrentValue>74</auc:RatedCurrentValue>
      </auc:RatedCurrent>
      <auc:RatedCurrent>
        <auc:RatedCurrentComponent>Fan motor</auc:RatedCurrentComponent>
        <auc:RatedCurrentType>Full-load</auc:RatedCurrentType>
        <auc:RatedCurrentValue>1.1</auc:RatedCurrentValue>
      </auc:RatedCurrent>
    </auc:RatedCurrents>
    <auc:DisconnectType>Unit-mounted</auc:DisconnectType>
  </auc:ElectricalCharacteristics>
</auc:RefrigerationSystem>
```

### Breaking changes

None. Every new element is optional (`minOccurs="0"`) and new enumeration values are only added, so all existing instance documents remain valid. This is a non-breaking (minor) change.

## References

- BuildingSync 2025 proposal [Add Optional Elements to All Assets](https://github.com/BuildingSync/schema/blob/develop-v2/proposals/2025/Add%20Optional%20Elements%20to%20All%20Assets.md)
- [Michigan State University, Bessey Hall chiller replacement drawings, project CP23031](https://ipf.msu.edu/sites/default/files/2023-10/CP23031_Drawings.pdf)
- [Massillon City Schools, East Elementary HVAC schedules, sheet M-501](https://mcgis.massillonohio.gov/archives/SitePlan/2023/Massillon%20City%20Schools/East%20side%20school/East%20Elem%20Drawings-%20July%20submission%20FINAL/Volume%202%20of%202/7%20-%20Mechanical/M-501%20-%20HVAC%20SCHEDULES.pdf)
- [City of Everett, Washington, supercenter refrigeration schedules in the public permit records](https://lfportal.everettwa.gov/WebLink/0/doc/1949476/Page176.aspx)
- [Lake Local Schools, new elementary school kitchen equipment bid drawings](https://www.lakeschools.org/Downloads/106986_Lake%20ES-%20Kitchen%20Equipment%20-%20Bid%20Drawings.pdf)
- [Michigan State University, Food Stores redundant refrigeration rack, project CP20901, addendum 1](https://ipf.msu.edu/documents/cp20901-food-stores-refrigerator-addendum-1)
