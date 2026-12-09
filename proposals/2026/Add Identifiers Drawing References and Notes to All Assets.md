# Add Identifiers, Drawing References and Notes to All Assets

## Overview

This proposal adds optional elements to all 35 asset `xs:complexType`s:

- `auc:EquipmentIdentifiers`: other identifiers, such as the name in the control system, an asset tag, a maintenance system ID or a serial number. `auc:EquipmentID` keeps the drawing tag.
- `auc:DocumentReferences`: the sheet, table and row of a linked file, such as a drawing set, where the asset's data appears.
- `auc:EquipmentNotes`: notes and remarks.
- `auc:LocationDescription`: a room name or number, next to the existing `auc:Location` list.
- `auc:OperatingWeight`, `auc:EquipmentLength`, `auc:EquipmentWidth` and `auc:EquipmentHeight`.

The change is non-breaking: every new element is optional.

## Justification

We reviewed the equipment schedules in the construction drawings of a large retail store and an office building. Of their 1,345 distinct schedule columns, 118 hold data of this kind:

| On the drawings                                                       | Columns | BuildingSync today                                                         |
| --------------------------------------------------------------------- | ------- | -------------------------------------------------------------------------- |
| Notes and remarks columns                                             | 55      | Notes only for domestic hot water, air infiltration and water infiltration |
| Weight                                                                | 19      | None                                                                       |
| Room-level location                                                   | 18      | `auc:Location` offers 11 fixed values, such as Roof and Mechanical Room    |
| Dimensions                                                            | 9       | None                                                                       |
| Free-text descriptions                                                | 8       | None                                                                       |
| Other identifiers, such as control point names and owner item numbers | 7       | `auc:EquipmentID` holds one value                                          |
| References to the written control sequence                            | 2       | None                                                                       |
| **Total**                                                             | **118** |                                                                            |

Notes are the most common column: 55 of the 111 table designs have one. Weight matters when rooftop equipment is replaced, because the roof must carry the new unit. Central-plant and refrigeration drawings in public sets give the same data: operating weights, overall dimensions, room names, case lengths, walk-in box sizes and notes (see References).

Software that extracts equipment from drawings must point each record back to its source, so a reviewer can check it. The 2025 proposal [Add Files](https://github.com/BuildingSync/schema/blob/develop-v2/proposals/2025/Add%20Files.md), in 2.7.0, added `auc:Files` and `auc:LinkedFiles`, which link to a whole file but not to a place in it.

Two related needs are already met by existing attributes, so this proposal adds nothing for them: `auc:Source` marks values on 409 elements as coming from drawings, design files or product specifications, and `auc:Status` marks equipment as Existing, Proposed or Past on 31 of the 35 asset types.

## Implementation

Add the following global elements. `auc:EquipmentIdentifier` reuses the existing `auc:IdentifierCustomName` and `auc:IdentifierValue` from `auc:PremisesIdentifier`, with its own label list because `auc:IdentifierLabel` lists premises identifiers such as tax parcels and Portfolio Manager IDs. The numeric elements carry the existing `auc:Source` attribute.

```xml
<xs:element name="EquipmentIdentifiers">
  <xs:annotation>
    <xs:documentation>Other identifiers for the asset, such as its name in the building control system, an asset tag, or a maintenance system ID. Equipment ID keeps the tag used on the drawings.</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:sequence>
      <xs:element name="EquipmentIdentifier" maxOccurs="unbounded">
        <xs:annotation>
          <xs:documentation>One identifier for the asset.</xs:documentation>
        </xs:annotation>
        <xs:complexType>
          <xs:sequence>
            <xs:element ref="auc:EquipmentIdentifierLabel"/>
            <xs:element ref="auc:IdentifierCustomName" minOccurs="0"/>
            <xs:element ref="auc:IdentifierValue"/>
          </xs:sequence>
        </xs:complexType>
      </xs:element>
    </xs:sequence>
  </xs:complexType>
</xs:element>
<xs:element name="EquipmentIdentifierLabel">
  <xs:annotation>
    <xs:documentation>Kind of identifier.</xs:documentation>
  </xs:annotation>
  <xs:simpleType>
    <xs:restriction base="xs:string">
      <xs:enumeration value="Control system name"/>
      <xs:enumeration value="Asset tag"/>
      <xs:enumeration value="Maintenance system ID"/>
      <xs:enumeration value="Serial number"/>
      <xs:enumeration value="Custom"/>
      <xs:enumeration value="Other"/>
    </xs:restriction>
  </xs:simpleType>
</xs:element>
<xs:element name="DocumentReferences">
  <xs:annotation>
    <xs:documentation>Places in linked files, such as construction drawings, where data for the asset appears.</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:sequence>
      <xs:element name="DocumentReference" maxOccurs="unbounded">
        <xs:annotation>
          <xs:documentation>A place in a linked file where data for the asset appears. IDref points to a File.</xs:documentation>
        </xs:annotation>
        <xs:complexType>
          <xs:sequence>
            <xs:element name="SheetNumber" type="xs:string" minOccurs="0">
              <xs:annotation>
                <xs:documentation>Sheet number within the file, for example "M-601".</xs:documentation>
              </xs:annotation>
            </xs:element>
            <xs:element name="TableTitle" type="xs:string" minOccurs="0">
              <xs:annotation>
                <xs:documentation>Title of the table on the sheet where the data appears, for example "Rooftop Unit Schedule".</xs:documentation>
              </xs:annotation>
            </xs:element>
            <xs:element name="RowLabel" type="xs:string" minOccurs="0">
              <xs:annotation>
                <xs:documentation>Label of the row in the table that describes the asset, usually its tag.</xs:documentation>
              </xs:annotation>
            </xs:element>
          </xs:sequence>
          <xs:attribute name="IDref" type="xs:IDREF" use="required"/>
        </xs:complexType>
      </xs:element>
    </xs:sequence>
  </xs:complexType>
</xs:element>
<xs:element name="EquipmentNotes" type="xs:string">
  <xs:annotation>
    <xs:documentation>Notes about the asset, such as remarks from an equipment schedule.</xs:documentation>
  </xs:annotation>
</xs:element>
<xs:element name="LocationDescription" type="xs:string">
  <xs:annotation>
    <xs:documentation>Location of the asset in words, such as a room name or number, where Location alone is not specific enough.</xs:documentation>
  </xs:annotation>
</xs:element>
<xs:element name="OperatingWeight">
  <xs:annotation>
    <xs:documentation>Operating weight of the asset. (lb)</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="EquipmentLength">
  <xs:annotation>
    <xs:documentation>Overall length of the asset. (in.)</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="EquipmentWidth">
  <xs:annotation>
    <xs:documentation>Overall width of the asset. (in.)</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="EquipmentHeight">
  <xs:annotation>
    <xs:documentation>Overall height of the asset. (in.)</xs:documentation>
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

In each of the following 35 `xs:complexType`s, insert these references directly after `auc:EquipmentID`, and insert `auc:LocationDescription` directly after `auc:Location`:

```xml
<xs:element ref="auc:EquipmentIdentifiers" minOccurs="0"/>
<xs:element ref="auc:DocumentReferences" minOccurs="0"/>
<xs:element ref="auc:EquipmentNotes" minOccurs="0"/>
<xs:element ref="auc:OperatingWeight" minOccurs="0"/>
<xs:element ref="auc:EquipmentLength" minOccurs="0"/>
<xs:element ref="auc:EquipmentWidth" minOccurs="0"/>
<xs:element ref="auc:EquipmentHeight" minOccurs="0"/>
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

`auc:DocumentReference` links to a `auc:File` by `IDref`, so the pull request also adds this row to `docs/linking_elements.md`:

```markdown
| DocumentReference | File | BuildingSync/Facilities/Facility/Files/File |
```

The pull request adds an example file with the new elements, including this fragment (synthetic values):

```xml
<auc:HVACSystem ID="HVACSystem-RTU-3" auc:Status="Proposed">
  <auc:Location>Roof</auc:Location>
  <auc:LocationDescription>Roof above sales floor, grid C-4</auc:LocationDescription>
  <auc:EquipmentID>RTU-3</auc:EquipmentID>
  <auc:EquipmentIdentifiers>
    <auc:EquipmentIdentifier>
      <auc:EquipmentIdentifierLabel>Control system name</auc:EquipmentIdentifierLabel>
      <auc:IdentifierValue>AHU_RTU3</auc:IdentifierValue>
    </auc:EquipmentIdentifier>
    <auc:EquipmentIdentifier>
      <auc:EquipmentIdentifierLabel>Asset tag</auc:EquipmentIdentifierLabel>
      <auc:IdentifierValue>A-10442</auc:IdentifierValue>
    </auc:EquipmentIdentifier>
  </auc:EquipmentIdentifiers>
  <auc:DocumentReferences>
    <auc:DocumentReference IDref="File-Mechanical-Drawings">
      <auc:SheetNumber>M-601</auc:SheetNumber>
      <auc:TableTitle>Rooftop Unit Schedule</auc:TableTitle>
      <auc:RowLabel>RTU-3</auc:RowLabel>
    </auc:DocumentReference>
  </auc:DocumentReferences>
  <auc:EquipmentNotes>Provide factory-mounted disconnect and roof curb.</auc:EquipmentNotes>
  <auc:OperatingWeight auc:Source="Drawings">2450</auc:OperatingWeight>
  <auc:EquipmentLength auc:Source="Drawings">120</auc:EquipmentLength>
  <auc:EquipmentWidth auc:Source="Drawings">60</auc:EquipmentWidth>
  <auc:EquipmentHeight auc:Source="Drawings">48</auc:EquipmentHeight>
</auc:HVACSystem>
```

### Breaking changes

None. Every new element is optional (`minOccurs="0"`) and new enumeration values are only added, so all existing instance documents remain valid. This is a non-breaking (minor) change.

## References

- GitHub issue: #TBD (open the issue first and link it here)
- BuildingSync 2025 proposal [Add Files](https://github.com/BuildingSync/schema/blob/develop-v2/proposals/2025/Add%20Files.md)
- [Michigan State University, Bessey Hall chiller replacement drawings, project CP23031](https://ipf.msu.edu/sites/default/files/2023-10/CP23031_Drawings.pdf)
- [Massillon City Schools, East Elementary HVAC schedules, sheet M-501](https://mcgis.massillonohio.gov/archives/SitePlan/2023/Massillon%20City%20Schools/East%20side%20school/East%20Elem%20Drawings-%20July%20submission%20FINAL/Volume%202%20of%202/7%20-%20Mechanical/M-501%20-%20HVAC%20SCHEDULES.pdf)
- [City of Everett, Washington, supercenter refrigeration schedules in the public permit records](https://lfportal.everettwa.gov/WebLink/0/doc/1949476/Page176.aspx)
- [Lake Local Schools, new elementary school kitchen equipment bid drawings](https://www.lakeschools.org/Downloads/106986_Lake%20ES-%20Kitchen%20Equipment%20-%20Bid%20Drawings.pdf)
