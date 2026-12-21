# Add Classification Codes to All Assets

## Overview

This proposal adds an optional `auc:ClassificationCodes` element to all 35 asset `xs:complexType`s, directly after `auc:EquipmentID`. It records the building element classification codes assigned to an asset, such as the ASTM E1557 UNIFORMAT II code D3050 for a packaged rooftop unit. An asset can carry several codes, from one system or from several. Each `auc:ClassificationCode` entry holds:

- `auc:ClassificationSystem`: UniFormat, MasterFormat, OmniClass, Custom or Other;
- `auc:ClassificationSystemCustomName`: the name of a Custom or Other system;
- `auc:ClassificationSystemVersion`: the edition or list the code comes from, because editions number the same element differently;
- `auc:ClassificationCodeValue`: the code itself;
- `auc:ClassificationCodeName`: the name of the code in that system.

The design follows `auc:PremisesIdentifiers`, which pairs a label from a list with a custom name and a value.

The change is non-breaking: every new element is optional.

## Justification

BuildingSync has no element for a classification code on an asset. Without one, equipment cannot be grouped by building element across files, tools or portfolios, and tools that assign codes put them in `auc:UserDefinedFields` under names of their own.

- [SEED Platform](https://github.com/SEED-platform/seed) stores each piece of equipment as an element, and every element must have a UNIFORMAT code. SEED's list has 721 codes in the NAVFAC Design-Build RFP Uniformat structure, at level 3 (D3050, Terminal and Package Units) and at level 4 (D305006, Package Units). A BuildingSync file cannot carry that code today, so equipment in a BuildingSync file cannot become SEED elements without a separate lookup.
- ASHRAE research project 1836-RP built its standard categorization of energy efficiency measures on a three-level hierarchy of building elements based on UNIFORMAT. A code on each asset lets measures and the assets they change be grouped the same way.
- Drawing schedules do not print classification codes. Tools assign them from the equipment type, through a crosswalk, and the same element has different codes in different editions and lists. The file must say which system and edition each code comes from.

The 2025 proposal [Add Optional Elements to All Assets](https://github.com/BuildingSync/schema/blob/develop-v2/proposals/2025/Add%20Optional%20Elements%20to%20All%20Assets.md), implemented in 2.7.0, set the precedent of adding the same optional elements to all 35 asset types.

## Implementation

Add the following global elements. Inside an `auc:ClassificationCode` entry, `auc:ClassificationSystem` and `auc:ClassificationCodeValue` are required. Existing documents are not affected, because the `auc:ClassificationCodes` container is optional.

```xml
<xs:element name="ClassificationCodes">
  <xs:annotation>
    <xs:documentation>Building element classification codes assigned to this asset, such as a UniFormat, MasterFormat, or OmniClass code. An asset can carry several codes, including codes from different classification systems.</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:sequence>
      <xs:element name="ClassificationCode" maxOccurs="unbounded">
        <xs:annotation>
          <xs:documentation>A single code from one classification system.</xs:documentation>
        </xs:annotation>
        <xs:complexType>
          <xs:sequence>
            <xs:element ref="auc:ClassificationSystem"/>
            <xs:element ref="auc:ClassificationSystemCustomName" minOccurs="0"/>
            <xs:element ref="auc:ClassificationSystemVersion" minOccurs="0"/>
            <xs:element ref="auc:ClassificationCodeValue"/>
            <xs:element ref="auc:ClassificationCodeName" minOccurs="0"/>
          </xs:sequence>
        </xs:complexType>
      </xs:element>
    </xs:sequence>
  </xs:complexType>
</xs:element>
<xs:element name="ClassificationSystem">
  <xs:annotation>
    <xs:documentation>Classification system that the code belongs to. UniFormat covers ASTM E1557 UNIFORMAT II, CSI/CSC UniFormat and lists that extend them to more levels. MasterFormat is CSI/CSC MasterFormat, and OmniClass is the OmniClass Construction Classification System. Use Classification System Version to identify the edition or list.</xs:documentation>
  </xs:annotation>
  <xs:simpleType>
    <xs:restriction base="xs:string">
      <xs:enumeration value="UniFormat"/>
      <xs:enumeration value="MasterFormat"/>
      <xs:enumeration value="OmniClass"/>
      <xs:enumeration value="Custom"/>
      <xs:enumeration value="Other"/>
    </xs:restriction>
  </xs:simpleType>
</xs:element>
<xs:element name="ClassificationSystemCustomName" type="xs:string">
  <xs:annotation>
    <xs:documentation>If "Custom" or "Other" is used as the Classification System, this term can be used to specify the name of the classification system.</xs:documentation>
  </xs:annotation>
</xs:element>
<xs:element name="ClassificationSystemVersion" type="xs:string">
  <xs:annotation>
    <xs:documentation>Name and edition of the published standard or code list that the code comes from, with its year or version number. Code meanings can differ between editions of the same system.</xs:documentation>
  </xs:annotation>
</xs:element>
<xs:element name="ClassificationCodeValue" type="xs:string">
  <xs:annotation>
    <xs:documentation>The code as it appears in the classification system, without its name.</xs:documentation>
  </xs:annotation>
</xs:element>
<xs:element name="ClassificationCodeName" type="xs:string">
  <xs:annotation>
    <xs:documentation>Name of the code as it appears in the classification system.</xs:documentation>
  </xs:annotation>
</xs:element>
```

In each of the following 35 `xs:complexType`s, insert this reference directly after `auc:EquipmentID`. If the electrical distribution proposal merges first, insert it after `auc:EquipmentID` in `auc:ElectricalDistributionSystemType` too.

```xml
<xs:element ref="auc:ClassificationCodes" minOccurs="0"/>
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

The pull request adds an example file with the new elements, including the fragment below (synthetic values).

```xml
<auc:HVACSystem ID="HVACSystem-RTU-1">
  <auc:EquipmentID>RTU-1</auc:EquipmentID>
  <auc:ClassificationCodes>
    <auc:ClassificationCode>
      <auc:ClassificationSystem>UniFormat</auc:ClassificationSystem>
      <auc:ClassificationSystemVersion>ASTM E1557-09 UNIFORMAT II</auc:ClassificationSystemVersion>
      <auc:ClassificationCodeValue>D3050</auc:ClassificationCodeValue>
      <auc:ClassificationCodeName>Terminal and Package Units</auc:ClassificationCodeName>
    </auc:ClassificationCode>
    <auc:ClassificationCode>
      <auc:ClassificationSystem>UniFormat</auc:ClassificationSystem>
      <auc:ClassificationSystemVersion>NAVFAC Design-Build RFP Uniformat Structure, level 4</auc:ClassificationSystemVersion>
      <auc:ClassificationCodeValue>D305006</auc:ClassificationCodeValue>
      <auc:ClassificationCodeName>Package Units</auc:ClassificationCodeName>
    </auc:ClassificationCode>
    <auc:ClassificationCode>
      <auc:ClassificationSystem>Custom</auc:ClassificationSystem>
      <auc:ClassificationSystemCustomName>Owner equipment class</auc:ClassificationSystemCustomName>
      <auc:ClassificationCodeValue>HVAC-RTU</auc:ClassificationCodeValue>
      <auc:ClassificationCodeName>Packaged rooftop unit</auc:ClassificationCodeName>
    </auc:ClassificationCode>
  </auc:ClassificationCodes>
</auc:HVACSystem>
```

### Breaking changes

None. Every new element is optional (`minOccurs="0"`), so all existing instance documents remain valid. This is a non-breaking (minor) change.

## References

- ASTM E1557, _Standard Classification for Building Elements and Related Sitework: UNIFORMAT II_
- SEED Platform [element model](https://github.com/SEED-platform/seed/blob/develop/backend/seed/models/elements.py) and [UNIFORMAT code list](https://github.com/SEED-platform/seed/blob/develop/backend/seed/lib/uniformat/uniformat.py)
- _Developing a standardized categorization system for energy efficiency measures (1836-RP)_, Science and Technology for the Built Environment, 2023, [doi:10.1080/23744731.2023.2279466](https://doi.org/10.1080/23744731.2023.2279466), with [data and code](https://github.com/retrofit-lab/ashrae-1836-rp-categorization)
- BuildingSync 2025 proposal [Add Optional Elements to All Assets](https://github.com/BuildingSync/schema/blob/develop-v2/proposals/2025/Add%20Optional%20Elements%20to%20All%20Assets.md)
