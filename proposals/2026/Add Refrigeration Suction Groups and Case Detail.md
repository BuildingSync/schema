# Add Refrigeration Suction Groups and Case Detail

## Overview

This proposal adds the data that supermarket and food service refrigeration schedules give for remote refrigeration: which rack or condensing unit serves each case and walk-in, the rack's suction groups and compressors, and the design data of each case, walk-in and unit cooler. All additions are optional:

- in `auc:CentralRefrigerationSystem`, `auc:SuctionGroups`, each suction group with its design saturated suction temperature and load, and the design refrigeration load of the whole system;
- in `auc:RefrigerationCompressor`, which may now repeat, the quantity, manufacturer, model, capacity and suction group of each compressor or set of identical compressors;
- in `auc:RefrigerationUnit`, links to the system and suction group that serve the case or walk-in, its circuit, case family and door count, design case and evaporator temperatures, refrigeration load, expansion valve type, defrost schedule, defrost heater and evaporator fan power, and its unit coolers.

The change is non-breaking: every new element is optional, and `auc:RefrigerationCompressor` only gains a higher `maxOccurs`.

## Justification

BuildingSync describes refrigeration either as a central system, with one compressor description and one suction temperature, or as a single refrigerated unit, whose size is in cubic feet and whose doors are true or false. Nothing links a case or walk-in to the rack or condensing unit that serves it. A supermarket rack serves dozens of cases and walk-ins from two or more suction groups, so most of its schedule has no place in BuildingSync today.

We reviewed the construction drawings of a large retail store, whose refrigeration schedules list about 40 cases and walk-ins on two suction groups and two condensing units. Of the 1,345 distinct schedule columns in its drawings and those of an office building, 70 are refrigeration columns with no complete element, and this proposal covers 61 of them:

| On the drawings                                                     | Columns | BuildingSync today                                             |
| ------------------------------------------------------------------- | ------- | -------------------------------------------------------------- |
| Unit coolers: quantity, make, model and capacity                    | 11      | None                                                           |
| Case type, door count and temperature class                         | 8       | Refrigerator, freezer or combination; doors true or false      |
| Case and walk-in temperatures: case, box, discharge air, evaporator | 6       | One suction vapor temperature per system                       |
| Case and walk-in refrigeration loads                                | 6       | None                                                           |
| Evaporator fan power                                                | 6       | None; lamp and anti-sweat heater power only                    |
| Defrost cycles per day, duration and heater power                   | 6       | Defrost type only                                              |
| Suction groups, their temperatures and loads                        | 5       | One system per suction group, unlinked                         |
| Compressor and evaporator capacities, compressor models             | 5       | One compressor description per system, with type and unloaders |
| Which system, suction group or circuit serves each case             | 4       | None                                                           |
| Expansion and pressure-regulating valves                            | 4       | Evaporator pressure regulators, true or false                  |
| **Total**                                                           | **61**  |                                                                |

The other nine columns are selection details or belong elsewhere: capacity safety factors, compressor rating bases, the transcritical gas cooler outlet temperature, the condenser temperature difference, which `auc:CondenserPlant` already holds, and the condenser design wet bulb, which belongs with design conditions.

Public drawing sets give the same data. The refrigeration schedules of a supercenter, a school kitchen's walk-in cooler and freezer, and a university food stores freezer list case and box temperatures, evaporator temperatures, case loads, door counts, case types, unit cooler counts, capacities and airflows, suction group temperatures and expansion valve types. A Bonneville Power Administration data set for a grocery store lists its compressors by suction group, with their capacities (see References).

These are also the inputs of building energy models. EnergyPlus describes a refrigerated case by its operating temperature, design evaporator temperature, capacity per unit length, length, and fan, lighting, anti-sweat and defrost power, with a defrost type and schedule, and it connects cases and walk-ins to the system and compressors that serve them. A BuildingSync file with these elements can feed such a model, or an audit of a store's refrigeration, without re-entering the schedules.

The refrigerated case families are those of the federal energy conservation standards for commercial refrigeration equipment, 10 CFR 431.62 and 431.66, so a case can be matched to its equipment class.

## Implementation

Add the following global elements after `auc:ReceiverCapacity`. The numeric elements carry the existing `auc:Source` attribute.

```xml
<xs:element name="RefrigerationLoad">
  <xs:annotation>
    <xs:documentation>Design refrigeration load: the heat that the refrigeration system must remove from the case, walk-in, suction group or system at design conditions, as listed on refrigeration schedules. (MMBtu/hr)</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="SuctionGroupID">
  <xs:annotation>
    <xs:documentation>ID number of the suction group that serves the case, walk-in or compressor.</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:attribute name="IDref" type="xs:IDREF" use="required"/>
  </xs:complexType>
</xs:element>
```

In `auc:CentralRefrigerationSystem`, change `auc:RefrigerationCompressor` from `minOccurs="0"` to `minOccurs="0" maxOccurs="unbounded"`, with this documentation:

```xml
<xs:element name="RefrigerationCompressor" minOccurs="0" maxOccurs="unbounded">
  <xs:annotation>
    <xs:documentation>A compressor of the system, or a set of identical compressors. Repeat for each compressor or set.</xs:documentation>
  </xs:annotation>
```

and add these elements at the end of its sequence, after `CrankcaseHeater`:

```xml
<xs:element ref="auc:Quantity" minOccurs="0"/>
<xs:element ref="auc:Manufacturer" minOccurs="0"/>
<xs:element ref="auc:ModelNumber" minOccurs="0"/>
<xs:element ref="auc:Capacity" minOccurs="0">
  <xs:annotation>
    <xs:documentation>Capacity of each compressor at its design conditions, such as the saturated suction temperature of its suction group.</xs:documentation>
  </xs:annotation>
</xs:element>
<xs:element ref="auc:CapacityUnits" minOccurs="0"/>
<xs:element ref="auc:SuctionGroupID" minOccurs="0"/>
```

Add these elements at the end of `auc:CentralRefrigerationSystem`, after `auc:CondenserPlantIDs`:

```xml
<xs:element ref="auc:RefrigerationLoad" minOccurs="0"/>
<xs:element name="SuctionGroups" minOccurs="0">
  <xs:annotation>
    <xs:documentation>Suction groups of the system. A suction group is a set of compressors that run at one suction temperature and serve the cases and walk-ins connected to it.</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:sequence>
      <xs:element name="SuctionGroup" maxOccurs="unbounded">
        <xs:annotation>
          <xs:documentation>One suction group of the system. Compressors, cases and walk-ins link to it with Suction Group ID.</xs:documentation>
        </xs:annotation>
        <xs:complexType>
          <xs:sequence>
            <xs:element name="SuctionGroupName" type="xs:string" minOccurs="0">
              <xs:annotation>
                <xs:documentation>Name or tag of the suction group, as written on the drawings.</xs:documentation>
              </xs:annotation>
            </xs:element>
            <xs:element name="SaturatedSuctionTemperature" minOccurs="0">
              <xs:annotation>
                <xs:documentation>Design saturated suction temperature of the suction group: the saturation temperature of the refrigerant at the suction pressure. Suction Vapor Temperature, on the system, is the temperature of the vapor returning to the compressors. (°F)</xs:documentation>
              </xs:annotation>
              <xs:complexType>
                <xs:simpleContent>
                  <xs:extension base="xs:decimal">
                    <xs:attribute ref="auc:Source"/>
                  </xs:extension>
                </xs:simpleContent>
              </xs:complexType>
            </xs:element>
            <xs:element ref="auc:RefrigerationLoad" minOccurs="0"/>
          </xs:sequence>
          <xs:attribute name="ID" type="xs:ID" use="required"/>
        </xs:complexType>
      </xs:element>
    </xs:sequence>
  </xs:complexType>
</xs:element>
```

Add these elements at the end of `auc:RefrigerationUnit`, after `RefrigerationEnergy`:

```xml
<xs:element name="CentralRefrigerationSystemID" minOccurs="0">
  <xs:annotation>
    <xs:documentation>ID number of the refrigeration system, such as a compressor rack or a remote condensing unit, that serves the case or walk-in. It points to a Refrigeration System whose category is Central Refrigeration System.</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:attribute name="IDref" type="xs:IDREF" use="required"/>
  </xs:complexType>
</xs:element>
<xs:element ref="auc:SuctionGroupID" minOccurs="0"/>
<xs:element name="RefrigerationCircuit" type="xs:string" minOccurs="0">
  <xs:annotation>
    <xs:documentation>Circuit of the refrigeration system that serves the case or walk-in, as written on the drawings.</xs:documentation>
  </xs:annotation>
</xs:element>
<xs:element name="RefrigeratedCaseFamily" minOccurs="0">
  <xs:annotation>
    <xs:documentation>Equipment family of a refrigerated display case, as defined for commercial refrigeration equipment in 10 CFR 431.62 and used to name its equipment classes in 10 CFR 431.66. The family includes whether the case has doors and how it is oriented, so Refrigerated Case Doors and Case Door Orientation, when given, should agree with it. Walk-ins are described by Door Configuration instead.</xs:documentation>
  </xs:annotation>
  <xs:simpleType>
    <xs:restriction base="xs:string">
      <xs:enumeration value="Vertical open"/>
      <xs:enumeration value="Semivertical open"/>
      <xs:enumeration value="Horizontal open"/>
      <xs:enumeration value="Vertical closed transparent"/>
      <xs:enumeration value="Vertical closed solid"/>
      <xs:enumeration value="Horizontal closed transparent"/>
      <xs:enumeration value="Horizontal closed solid"/>
      <xs:enumeration value="Service over counter"/>
      <xs:enumeration value="Pull-down"/>
      <xs:enumeration value="Other"/>
      <xs:enumeration value="Unknown"/>
    </xs:restriction>
  </xs:simpleType>
</xs:element>
<xs:element name="NumberOfCaseDoors" minOccurs="0">
  <xs:annotation>
    <xs:documentation>Number of doors on the case or walk-in, such as glass reach-in doors.</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:integer">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="CaseTemperature" minOccurs="0">
  <xs:annotation>
    <xs:documentation>Design air temperature that the case or walk-in maintains, as listed on its schedule, such as the discharge air temperature of a case or the box temperature of a walk-in. (°F)</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="EvaporatorTemperature" minOccurs="0">
  <xs:annotation>
    <xs:documentation>Design saturated evaporating temperature of the case or walk-in. (°F)</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element ref="auc:RefrigerationLoad" minOccurs="0"/>
<xs:element name="ExpansionValveType" minOccurs="0">
  <xs:annotation>
    <xs:documentation>Type of expansion device that feeds refrigerant to the evaporator.</xs:documentation>
  </xs:annotation>
  <xs:simpleType>
    <xs:restriction base="xs:string">
      <xs:enumeration value="Thermostatic"/>
      <xs:enumeration value="Electronic"/>
      <xs:enumeration value="Capillary tube"/>
      <xs:enumeration value="Fixed orifice"/>
      <xs:enumeration value="Other"/>
      <xs:enumeration value="Unknown"/>
    </xs:restriction>
  </xs:simpleType>
</xs:element>
<xs:element name="DefrostingCyclesPerDay" minOccurs="0">
  <xs:annotation>
    <xs:documentation>Number of scheduled defrost cycles per day.</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:integer">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="DefrostingDuration" minOccurs="0">
  <xs:annotation>
    <xs:documentation>Duration of each scheduled defrost cycle, or its fail-safe time if only that is given. (min)</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="DefrostingHeaterPower" minOccurs="0">
  <xs:annotation>
    <xs:documentation>Total real power of the electric defrost heaters of the case or walk-in. (W)</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="EvaporatorFanPower" minOccurs="0">
  <xs:annotation>
    <xs:documentation>Total real power of the evaporator fans of the case or walk-in. (W)</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="UnitCoolers" minOccurs="0">
  <xs:annotation>
    <xs:documentation>Unit coolers (evaporators) of a walk-in or other refrigerated room.</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:sequence>
      <xs:element name="UnitCooler" maxOccurs="unbounded">
        <xs:annotation>
          <xs:documentation>A unit cooler, or a set of identical unit coolers.</xs:documentation>
        </xs:annotation>
        <xs:complexType>
          <xs:sequence>
            <xs:element ref="auc:Quantity" minOccurs="0"/>
            <xs:element ref="auc:Manufacturer" minOccurs="0"/>
            <xs:element ref="auc:ModelNumber" minOccurs="0"/>
            <xs:element ref="auc:Capacity" minOccurs="0">
              <xs:annotation>
                <xs:documentation>Capacity of each unit cooler at its design conditions.</xs:documentation>
              </xs:annotation>
            </xs:element>
            <xs:element ref="auc:CapacityUnits" minOccurs="0"/>
            <xs:element name="UnitCoolerAirFlowRate" minOccurs="0">
              <xs:annotation>
                <xs:documentation>Airflow of each unit cooler. (cfm)</xs:documentation>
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
```

Add two rows to `docs/linking_elements.md`:

| element_name                 | linked elements     | full paths                                                                                                                                                          |
| ---------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CentralRefrigerationSystemID | RefrigerationSystem | BuildingSync/Facilities/Facility/Systems/RefrigerationSystems/RefrigerationSystem                                                                                   |
| SuctionGroupID               | SuctionGroup        | BuildingSync/Facilities/Facility/Systems/RefrigerationSystems/RefrigerationSystem/RefrigerationSystemCategory/CentralRefrigerationSystem/SuctionGroups/SuctionGroup |

Unchanged: `auc:NetRefrigerationCapacity`, `auc:RefrigeratedCaseDoors`, `auc:DefrostingType`, `auc:LampPower` and `auc:AntiSweatHeaters`. A remote condenser stays an `auc:CondenserPlant` linked through `auc:CondenserPlantIDs`, with its condensing temperature, design ambient temperature and temperature difference. Not included: refrigeration controllers, which a controls proposal could cover, capacity safety factors and compressor rating bases, and transcritical CO2 gas cooler design.

The description of the existing `auc:SuctionVaporTemperature` gains a sentence that points to the new element, because the two are different quantities:

```xml
<xs:documentation>The temperature of the refrigerant vapor returning to the compressor or condensing unit. The design saturated suction temperature of each suction group is in Saturated Suction Temperature. (°F)</xs:documentation>
```

The pull request adds an example file with the new elements, including the fragments below (synthetic values): a rack with two suction groups, and a low-temperature case that it serves.

```xml
<auc:RefrigerationSystem ID="RefrigerationSystem-RACK-A">
  <auc:RefrigerationSystemCategory>
    <auc:CentralRefrigerationSystem>
      <auc:Refrigerant>R448a</auc:Refrigerant>
      <auc:RefrigerantCharge auc:Source="Drawings">900</auc:RefrigerantCharge>
      <auc:ReceiverCapacity auc:Source="Drawings">1100</auc:ReceiverCapacity>
      <auc:EvaporatorPressureRegulators>true</auc:EvaporatorPressureRegulators>
      <auc:RefrigerationCompressor ID="RefrigerationCompressor-A-LT">
        <auc:RefrigerationCompressorType>Scroll</auc:RefrigerationCompressorType>
        <auc:Quantity auc:Source="Drawings">3</auc:Quantity>
        <auc:Manufacturer>Example Compressor Co.</auc:Manufacturer>
        <auc:ModelNumber>EX-LT25</auc:ModelNumber>
        <auc:Capacity auc:Source="Drawings">28000</auc:Capacity>
        <auc:CapacityUnits>Btu/hr</auc:CapacityUnits>
        <auc:SuctionGroupID IDref="SuctionGroup-A-LT"/>
      </auc:RefrigerationCompressor>
      <auc:RefrigerationCompressor ID="RefrigerationCompressor-A-MT">
        <auc:RefrigerationCompressorType>Reciprocating</auc:RefrigerationCompressorType>
        <auc:Quantity auc:Source="Drawings">4</auc:Quantity>
        <auc:Manufacturer>Example Compressor Co.</auc:Manufacturer>
        <auc:ModelNumber>EX-MT50</auc:ModelNumber>
        <auc:Capacity auc:Source="Drawings">52000</auc:Capacity>
        <auc:CapacityUnits>Btu/hr</auc:CapacityUnits>
        <auc:SuctionGroupID IDref="SuctionGroup-A-MT"/>
      </auc:RefrigerationCompressor>
      <auc:RefrigerationLoad auc:Source="Drawings">0.23</auc:RefrigerationLoad>
      <auc:SuctionGroups>
        <auc:SuctionGroup ID="SuctionGroup-A-LT">
          <auc:SuctionGroupName>A-LT</auc:SuctionGroupName>
          <auc:SaturatedSuctionTemperature auc:Source="Drawings">-25</auc:SaturatedSuctionTemperature>
          <auc:RefrigerationLoad auc:Source="Drawings">0.068</auc:RefrigerationLoad>
        </auc:SuctionGroup>
        <auc:SuctionGroup ID="SuctionGroup-A-MT">
          <auc:SuctionGroupName>A-MT</auc:SuctionGroupName>
          <auc:SaturatedSuctionTemperature auc:Source="Drawings">18</auc:SaturatedSuctionTemperature>
          <auc:RefrigerationLoad auc:Source="Drawings">0.162</auc:RefrigerationLoad>
        </auc:SuctionGroup>
      </auc:SuctionGroups>
    </auc:CentralRefrigerationSystem>
  </auc:RefrigerationSystemCategory>
  <auc:EquipmentID>RACK-A</auc:EquipmentID>
</auc:RefrigerationSystem>

<auc:RefrigerationSystem ID="RefrigerationSystem-A01">
  <auc:RefrigerationSystemCategory>
    <auc:RefrigerationUnit>
      <auc:RefrigerationUnitType>Freezer</auc:RefrigerationUnitType>
      <auc:RefrigeratedCaseDoors>true</auc:RefrigeratedCaseDoors>
      <auc:CaseDoorOrientation>Vertical</auc:CaseDoorOrientation>
      <auc:DefrostingType>Electric</auc:DefrostingType>
      <auc:CentralRefrigerationSystemID IDref="RefrigerationSystem-RACK-A"/>
      <auc:SuctionGroupID IDref="SuctionGroup-A-LT"/>
      <auc:RefrigerationCircuit>A-1</auc:RefrigerationCircuit>
      <auc:RefrigeratedCaseFamily>Vertical closed transparent</auc:RefrigeratedCaseFamily>
      <auc:NumberOfCaseDoors auc:Source="Drawings">5</auc:NumberOfCaseDoors>
      <auc:CaseTemperature auc:Source="Drawings">-10</auc:CaseTemperature>
      <auc:EvaporatorTemperature auc:Source="Drawings">-20</auc:EvaporatorTemperature>
      <auc:RefrigerationLoad auc:Source="Drawings">0.0042</auc:RefrigerationLoad>
      <auc:ExpansionValveType>Electronic</auc:ExpansionValveType>
      <auc:DefrostingCyclesPerDay auc:Source="Drawings">1</auc:DefrostingCyclesPerDay>
      <auc:DefrostingDuration auc:Source="Drawings">40</auc:DefrostingDuration>
      <auc:DefrostingHeaterPower auc:Source="Drawings">2600</auc:DefrostingHeaterPower>
      <auc:EvaporatorFanPower auc:Source="Drawings">230</auc:EvaporatorFanPower>
    </auc:RefrigerationUnit>
  </auc:RefrigerationSystemCategory>
  <auc:EquipmentID>A01</auc:EquipmentID>
  <auc:EquipmentLength auc:Source="Drawings">150</auc:EquipmentLength>
</auc:RefrigerationSystem>
```

### Breaking changes

None for instance documents. Every new element is optional (`minOccurs="0"`), and raising the `maxOccurs` of `auc:RefrigerationCompressor` from 1 to unbounded only allows more, so all existing instance documents remain valid. Code generated from the schema, such as data bindings, will see `auc:RefrigerationCompressor` as a list. This is a non-breaking (minor) change.

## References

- U.S. Code of Federal Regulations, [10 CFR 431.62](https://www.ecfr.gov/current/title-10/chapter-II/subchapter-D/part-431/subpart-C/section-431.62), definitions for commercial refrigeration equipment, and 10 CFR 431.66, energy conservation standards
- EnergyPlus Input Output Reference, [Group – Refrigeration](https://bigladdersoftware.com/epx/docs/9-0/input-output-reference/group-refrigeration.html): Refrigeration:Case, Refrigeration:WalkIn and the detailed refrigeration system objects
- [City of Everett, Washington, supercenter refrigeration schedules in the public permit records](https://lfportal.everettwa.gov/WebLink/0/doc/1949476/Page176.aspx)
- [Lake Local Schools, new elementary school kitchen equipment bid drawings](https://www.lakeschools.org/Downloads/106986_Lake%20ES-%20Kitchen%20Equipment%20-%20Bid%20Drawings.pdf)
- [Michigan State University, Food Stores redundant refrigeration rack, project CP20901, addendum 1](https://ipf.msu.edu/documents/cp20901-food-stores-refrigerator-addendum-1)
- [Bonneville Power Administration, Refrigeration Data Share, grocery store system 003](https://www.bpa.gov/-/media/Aep/energy-efficiency/emerging-technologies/system-003.pdf)
- BuildingSync 2026 proposal [Add Refrigerants, RefrigerantCharge and ReceiverCapacity](https://github.com/BuildingSync/schema/blob/develop-v2/proposals/2026/Add%20Refrigerants%20RefrigerantCharge%20and%20ReceiverCapacity.md)
