# Add Electrical Distribution Equipment

## Overview

This proposal adds electrical distribution equipment to BuildingSync as a new asset type, `auc:ElectricalDistributionSystemType`, in a new optional collection, `auc:Systems/auc:ElectricalDistributionSystems`. It covers switchboards, switchgear, panelboards, motor control centers, transformers, transfer switches, enclosed breakers, disconnect switches and busway. Each piece of equipment records:

- its type, and whether it is the service entrance equipment;
- the voltage and configuration of the circuits it distributes, for example 208Y/120 V, three-phase four-wire;
- its bus rating, main device type and rating, and short-circuit current rating;
- for a transformer, its kVA rating;
- the connected load and demand load from its schedule;
- the same optional elements as the other 35 asset types: condition, identifiers, drawing references, manufacturer, location, year installed and so on, and `auc:ElectricalCharacteristics` for the circuit that feeds it.

It also adds `auc:ElectricalDistributionSystemID` to `auc:ElectricalCharacteristics`. This link points from any asset, including other distribution equipment, to the equipment that supplies it, so a file can trace a rooftop unit to its panel, the panel to its transformer and the transformer to the main switchboard. Finally, it adds Electrical Distribution to the list of system categories that a measure can affect.

The change is non-breaking: every new element is optional, and the new enumeration value is only added.

## Justification

BuildingSync has generators, photovoltaics, batteries and meters, but no element for the equipment between them and the loads. With the recently merged `auc:ElectricalCharacteristics`, every asset can record its panel and circuit in `auc:PanelCircuitReference`, but only as text, and the panel itself cannot be described. That proposal left panels, transformers and circuits as objects of their own for a larger change.

We reviewed the construction drawings of a large retail store and an office building. The store's set has 27 panel schedules, 19 electrical connection schedules and a one-line diagram, and the office building's set has six sheets of panel schedules, a one-line diagram and load calculations. Of the 1,345 distinct schedule columns in the two sets, 50 describe distribution equipment or its place in the system:

| On the drawings                                                                 | Columns | BuildingSync today                   |
| ------------------------------------------------------------------------------- | ------- | ------------------------------------ |
| Panel headings: name, location, voltage, phase and wires, bus rating, main, AIC | 18      | None                                 |
| Panel totals: connected and demand load and current                             | 13      | None                                 |
| Switchboards, transformers and transfer switches: amps, voltage, kVA, AIC       | 10      | None                                 |
| The panel that feeds each piece of equipment                                    | 7       | `auc:PanelCircuitReference`, as text |
| The panel or switchboard that feeds each panel                                  | 2       | None                                 |
| **Total**                                                                       | **50**  |                                      |

These values matter for electrification and for asset management:

- Service and panel capacity decide whether a building can add heat pumps, electric water heating, induction cooking or vehicle chargers without an electrical upgrade. The bus rating, main device rating and demand load of the service entrance equipment and of each panel give that capacity, and the links show which panel each new load would join.
- BuildingSync already lists the measure Upgrade transformers, under `auc:EnergyDistributionSystems`, but a measure cannot point to the transformer it replaces, because transformers are not assets.
- [SEED Platform](https://github.com/SEED-platform/seed) keys equipment elements to UNIFORMAT codes, and its list has six codes for distribution equipment under D5010, Electrical Service and Distribution: main transformers, service entrance equipment, interior distribution transformers, panelboards, enclosed circuit breakers and motor control centers. None of them can come from a BuildingSync file today. Facility condition assessments and capital plans track the same equipment.

Panel schedules also list each circuit, with its number, description, poles, breaker rating and load on each phase: 27 more columns in the two sets. This proposal leaves circuits out. Each asset can already give its circuit numbers in `auc:PanelCircuitReference`, and the new link gives the panel. Circuits as objects of their own could follow in a later proposal if a use case needs them.

## Implementation

Add the following `xs:complexType` after `auc:OnsiteStorageTransmissionGenerationSystemType`. The numeric elements carry the existing `auc:Source` attribute. The type ends with the optional elements that the other asset types share. It has no `auc:Controls` element. If the ClassificationCodes proposal merges first, add `<xs:element ref="auc:ClassificationCodes" minOccurs="0"/>` after `auc:EquipmentID`, as in the other asset types.

```xml
<xs:complexType name="ElectricalDistributionSystemType">
  <xs:sequence>
    <xs:element name="ElectricalDistributionEquipmentType" minOccurs="0">
      <xs:annotation>
        <xs:documentation>Type of electrical distribution equipment.</xs:documentation>
      </xs:annotation>
      <xs:simpleType>
        <xs:restriction base="xs:string">
          <xs:enumeration value="Switchboard"/>
          <xs:enumeration value="Switchgear"/>
          <xs:enumeration value="Panelboard"/>
          <xs:enumeration value="Motor control center"/>
          <xs:enumeration value="Dry-type transformer"/>
          <xs:enumeration value="Liquid-immersed transformer"/>
          <xs:enumeration value="Automatic transfer switch"/>
          <xs:enumeration value="Manual transfer switch"/>
          <xs:enumeration value="Enclosed circuit breaker"/>
          <xs:enumeration value="Disconnect switch"/>
          <xs:enumeration value="Busway"/>
          <xs:enumeration value="Other"/>
          <xs:enumeration value="Unknown"/>
        </xs:restriction>
      </xs:simpleType>
    </xs:element>
    <xs:element name="ServiceEntranceEquipment" type="xs:boolean" minOccurs="0">
      <xs:annotation>
        <xs:documentation>True if the equipment is service entrance equipment, the first equipment after the utility service, such as the main switchboard.</xs:documentation>
      </xs:annotation>
    </xs:element>
    <xs:element name="DistributionVoltage" minOccurs="0">
      <xs:annotation>
        <xs:documentation>Nominal line-to-line voltage of the circuits that the equipment distributes, for example 208 for a 208Y/120 V panelboard. For a transformer, the secondary voltage. The voltage that supplies the equipment, such as the primary voltage of a transformer, is given in Electrical Characteristics. (V)</xs:documentation>
      </xs:annotation>
      <xs:complexType>
        <xs:simpleContent>
          <xs:extension base="xs:decimal">
            <xs:attribute ref="auc:Source"/>
          </xs:extension>
        </xs:simpleContent>
      </xs:complexType>
    </xs:element>
    <xs:element name="VoltageConfiguration" minOccurs="0">
      <xs:annotation>
        <xs:documentation>Phase and wire configuration of the circuits that the equipment distributes. For example, a panelboard scheduled as 208Y/120 V, 3 phase, 4 wire is a three-phase four-wire wye. For a transformer, the configuration of the secondary.</xs:documentation>
      </xs:annotation>
      <xs:simpleType>
        <xs:restriction base="xs:string">
          <xs:enumeration value="Three-phase four-wire wye"/>
          <xs:enumeration value="Three-phase three-wire wye"/>
          <xs:enumeration value="Three-phase three-wire delta"/>
          <xs:enumeration value="Three-phase four-wire delta"/>
          <xs:enumeration value="Single-phase three-wire"/>
          <xs:enumeration value="Single-phase two-wire"/>
          <xs:enumeration value="Other"/>
          <xs:enumeration value="Unknown"/>
        </xs:restriction>
      </xs:simpleType>
    </xs:element>
    <xs:element name="BusRating" minOccurs="0">
      <xs:annotation>
        <xs:documentation>Continuous current rating of the bus of the equipment. (A)</xs:documentation>
      </xs:annotation>
      <xs:complexType>
        <xs:simpleContent>
          <xs:extension base="xs:decimal">
            <xs:attribute ref="auc:Source"/>
          </xs:extension>
        </xs:simpleContent>
      </xs:complexType>
    </xs:element>
    <xs:element name="MainDeviceType" minOccurs="0">
      <xs:annotation>
        <xs:documentation>Type of main overcurrent device of the equipment. Main lugs only means that the equipment has no main device and is protected by the device that feeds it.</xs:documentation>
      </xs:annotation>
      <xs:simpleType>
        <xs:restriction base="xs:string">
          <xs:enumeration value="Main circuit breaker"/>
          <xs:enumeration value="Main fusible switch"/>
          <xs:enumeration value="Main lugs only"/>
          <xs:enumeration value="Other"/>
          <xs:enumeration value="Unknown"/>
        </xs:restriction>
      </xs:simpleType>
    </xs:element>
    <xs:element name="MainDeviceRating" minOccurs="0">
      <xs:annotation>
        <xs:documentation>Trip or fuse rating of the main overcurrent device. (A)</xs:documentation>
      </xs:annotation>
      <xs:complexType>
        <xs:simpleContent>
          <xs:extension base="xs:decimal">
            <xs:attribute ref="auc:Source"/>
          </xs:extension>
        </xs:simpleContent>
      </xs:complexType>
    </xs:element>
    <xs:element name="ShortCircuitCurrentRating" minOccurs="0">
      <xs:annotation>
        <xs:documentation>Short-circuit current rating of the equipment, or the interrupting rating of its devices, as listed on the drawings, for example 65 for 65,000 AIC. (kA)</xs:documentation>
      </xs:annotation>
      <xs:complexType>
        <xs:simpleContent>
          <xs:extension base="xs:decimal">
            <xs:attribute ref="auc:Source"/>
          </xs:extension>
        </xs:simpleContent>
      </xs:complexType>
    </xs:element>
    <xs:element name="TransformerRating" minOccurs="0">
      <xs:annotation>
        <xs:documentation>Nameplate rating of a transformer. (kVA)</xs:documentation>
      </xs:annotation>
      <xs:complexType>
        <xs:simpleContent>
          <xs:extension base="xs:decimal">
            <xs:attribute ref="auc:Source"/>
          </xs:extension>
        </xs:simpleContent>
      </xs:complexType>
    </xs:element>
    <xs:element name="ConnectedLoad" minOccurs="0">
      <xs:annotation>
        <xs:documentation>Total connected load of the circuits that the equipment serves, as given on its schedule. (kVA)</xs:documentation>
      </xs:annotation>
      <xs:complexType>
        <xs:simpleContent>
          <xs:extension base="xs:decimal">
            <xs:attribute ref="auc:Source"/>
          </xs:extension>
        </xs:simpleContent>
      </xs:complexType>
    </xs:element>
    <xs:element name="DemandLoad" minOccurs="0">
      <xs:annotation>
        <xs:documentation>Estimated demand load of the circuits that the equipment serves, as calculated on its schedule, for example under NFPA 70 (National Electrical Code) Article 220. (kVA)</xs:documentation>
      </xs:annotation>
      <xs:complexType>
        <xs:simpleContent>
          <xs:extension base="xs:decimal">
            <xs:attribute ref="auc:Source"/>
          </xs:extension>
        </xs:simpleContent>
      </xs:complexType>
    </xs:element>
    <xs:element name="ElectricalDistributionSystemCondition" type="auc:EquipmentCondition" minOccurs="0">
      <xs:annotation>
        <xs:documentation>Description of the electrical distribution equipment's condition.</xs:documentation>
      </xs:annotation>
    </xs:element>
    <xs:element ref="auc:ThirdPartyCertification" minOccurs="0"/>
    <xs:element ref="auc:Quantity" minOccurs="0"/>
    <xs:element ref="auc:YearInstalled" minOccurs="0"/>
    <xs:element ref="auc:YearOfManufacture" minOccurs="0"/>
    <xs:element ref="auc:PrimaryFuel" minOccurs="0"/>
    <xs:element ref="auc:Manufacturer" minOccurs="0"/>
    <xs:element ref="auc:ModelNumber" minOccurs="0"/>
    <xs:element ref="auc:Location" minOccurs="0"/>
    <xs:element ref="auc:LocationDescription" minOccurs="0"/>
    <xs:element ref="auc:LinkedPremises" minOccurs="0"/>
    <xs:element ref="auc:LinkedFiles" minOccurs="0"/>
    <xs:element ref="auc:UserDefinedFields" minOccurs="0"/>
    <xs:element ref="auc:EquipmentID" minOccurs="0"/>
    <xs:element ref="auc:EquipmentIdentifiers" minOccurs="0"/>
    <xs:element ref="auc:DocumentReferences" minOccurs="0"/>
    <xs:element ref="auc:EquipmentNotes" minOccurs="0"/>
    <xs:element ref="auc:OperatingWeight" minOccurs="0"/>
    <xs:element ref="auc:EquipmentLength" minOccurs="0"/>
    <xs:element ref="auc:EquipmentWidth" minOccurs="0"/>
    <xs:element ref="auc:EquipmentHeight" minOccurs="0"/>
    <xs:element ref="auc:ElectricalCharacteristics" minOccurs="0"/>
  </xs:sequence>
  <xs:attribute name="ID" type="xs:ID" use="required"/>
  <xs:attribute ref="auc:Status"/>
</xs:complexType>
```

Add this collection to `auc:Systems`, after `auc:OnsiteStorageTransmissionGenerationSystems`:

```xml
<xs:element name="ElectricalDistributionSystems" minOccurs="0">
  <xs:annotation>
    <xs:documentation>Electrical distribution equipment, such as switchboards, panelboards, transformers and transfer switches.</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:sequence>
      <xs:element name="ElectricalDistributionSystem" type="auc:ElectricalDistributionSystemType" maxOccurs="unbounded"/>
    </xs:sequence>
  </xs:complexType>
</xs:element>
```

Add this global element, and insert a reference to it in `auc:ElectricalCharacteristics`, directly after `auc:PanelCircuitReference`. The reference may repeat, so that a transfer switch can link to its normal and emergency sources.

```xml
<xs:element name="ElectricalDistributionSystemID">
  <xs:annotation>
    <xs:documentation>ID number of the electrical distribution equipment, such as a panelboard or switchboard, that supplies the asset. For distribution equipment, the equipment that feeds it. Use one element for each source, for example for both sources of a transfer switch.</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:attribute name="IDref" type="xs:IDREF" use="required"/>
  </xs:complexType>
</xs:element>
<xs:element ref="auc:ElectricalDistributionSystemID" minOccurs="0" maxOccurs="unbounded"/>
```

Add the value Electrical Distribution to the enumeration of `auc:SystemCategoryAffected`, after Onsite Storage, Transmission, Generation:

```xml
<xs:enumeration value="Electrical Distribution"/>
```

Add a row for `auc:ElectricalDistributionSystemID` to `docs/linking_elements.md`:

| element_name                   | linked elements              | full paths                                                                                          |
| ------------------------------ | ---------------------------- | --------------------------------------------------------------------------------------------------- |
| ElectricalDistributionSystemID | ElectricalDistributionSystem | BuildingSync/Facilities/Facility/Systems/ElectricalDistributionSystems/ElectricalDistributionSystem |

Unchanged: `auc:PanelCircuitReference`, and the generators, photovoltaics and batteries in `auc:OnsiteStorageTransmissionGenerationSystems`. Not included: circuits as objects of their own, conductors and conduit, and plug-in power products such as drop cords and power poles.

The pull request adds an example file with the new elements, including the fragments below (synthetic values): a rooftop unit fed from panelboard HP-1, and HP-1 fed from the main switchboard.

```xml
<auc:HVACSystem ID="HVACSystem-RTU-1">
  <auc:EquipmentID>RTU-1</auc:EquipmentID>
  <auc:ElectricalCharacteristics>
    <auc:RatedVoltage auc:Source="Drawings">460</auc:RatedVoltage>
    <auc:PhaseCount>3</auc:PhaseCount>
    <auc:RatedFrequency>60</auc:RatedFrequency>
    <auc:MinimumCircuitAmpacity auc:Source="Drawings">38</auc:MinimumCircuitAmpacity>
    <auc:MaximumOvercurrentProtection auc:Source="Drawings">50</auc:MaximumOvercurrentProtection>
    <auc:PanelCircuitReference>HP-1 1,3,5</auc:PanelCircuitReference>
    <auc:ElectricalDistributionSystemID IDref="ElectricalDistributionSystem-HP-1"/>
  </auc:ElectricalCharacteristics>
</auc:HVACSystem>

<auc:ElectricalDistributionSystem ID="ElectricalDistributionSystem-HP-1">
  <auc:ElectricalDistributionEquipmentType>Panelboard</auc:ElectricalDistributionEquipmentType>
  <auc:DistributionVoltage auc:Source="Drawings">480</auc:DistributionVoltage>
  <auc:VoltageConfiguration>Three-phase four-wire wye</auc:VoltageConfiguration>
  <auc:BusRating auc:Source="Drawings">400</auc:BusRating>
  <auc:MainDeviceType>Main circuit breaker</auc:MainDeviceType>
  <auc:MainDeviceRating auc:Source="Drawings">400</auc:MainDeviceRating>
  <auc:ShortCircuitCurrentRating auc:Source="Drawings">35</auc:ShortCircuitCurrentRating>
  <auc:ConnectedLoad auc:Source="Drawings">238</auc:ConnectedLoad>
  <auc:DemandLoad auc:Source="Drawings">190</auc:DemandLoad>
  <auc:YearInstalled>2009</auc:YearInstalled>
  <auc:LocationDescription>Electrical room</auc:LocationDescription>
  <auc:EquipmentID>HP-1</auc:EquipmentID>
  <auc:DocumentReferences>
    <auc:DocumentReference IDref="File-Electrical-Drawings">
      <auc:SheetNumber>E-602</auc:SheetNumber>
      <auc:TableTitle>Panel Schedule HP-1</auc:TableTitle>
    </auc:DocumentReference>
  </auc:DocumentReferences>
  <auc:ElectricalCharacteristics>
    <auc:RatedVoltage auc:Source="Drawings">480</auc:RatedVoltage>
    <auc:PhaseCount>3</auc:PhaseCount>
    <auc:RatedFrequency>60</auc:RatedFrequency>
    <auc:PanelCircuitReference>MSB 2</auc:PanelCircuitReference>
    <auc:ElectricalDistributionSystemID IDref="ElectricalDistributionSystem-MSB"/>
  </auc:ElectricalCharacteristics>
</auc:ElectricalDistributionSystem>
```

### Breaking changes

None. Every new element is optional (`minOccurs="0"`) and the new enumeration value is only added, so all existing instance documents remain valid. This is a non-breaking (minor) change.

## References

- BuildingSync 2026 proposal [Add ElectricalCharacteristics to All Assets](https://github.com/BuildingSync/schema/blob/develop-v2/proposals/2026/Add%20ElectricalCharacteristics%20to%20All%20Assets.md)
- BuildingSync 2025 proposal [Add Optional Elements to All Assets](https://github.com/BuildingSync/schema/blob/develop-v2/proposals/2025/Add%20Optional%20Elements%20to%20All%20Assets.md)
- NFPA 70, _National Electrical Code_, Article 220, Branch-Circuit, Feeder, and Service Load Calculations
- SEED Platform [UNIFORMAT code list](https://github.com/SEED-platform/seed/blob/develop/backend/seed/lib/uniformat/uniformat.py), which follows the NAVFAC Design-Build RFP Uniformat structure
