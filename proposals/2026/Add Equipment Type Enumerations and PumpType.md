# Add Equipment Type Enumerations and PumpType

## Overview

This proposal adds enumeration values to six existing lists, for transfer and relief fans, three pump applications, unit and cabinet unit heaters, fin-tube radiation, track and wall-mounted lighting, and LoRaWAN. It also adds an optional `PumpType` list to `auc:PumpSystemType`, after `auc:PumpApplication`.

The change is non-breaking.

## Justification

Each value below appears on construction drawings and today must be reported as `Other`:

| Values to add                                                                                | Element                                              | Seen on                                                                                                  |
| -------------------------------------------------------------------------------------------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Transfer, Relief                                                                             | `auc:FanApplication` (in `auc:FanSystemType`)        | Fan schedules                                                                                            |
| Heating Hot Water, Heat Recovery, Radiant                                                    | `auc:PumpApplication` (in `auc:PumpSystemType`)      | Office building and school pump schedules                                                                |
| Unit heater, Cabinet unit heater                                                             | `auc:FanCoilType`                                    | Office building heater schedule                                                                          |
| Fin-tube radiation                                                                           | `auc:ConvectionType`                                 | Office building heater schedule                                                                          |
| Track, Wall-mounted                                                                          | `auc:InstallationType` (in `auc:LightingSystemType`) | Luminaire schedules                                                                                      |
| LoRaWAN                                                                                      | `auc:CommunicationProtocolDigitalType`               | Wireless case temperature sensors in a retail store                                                      |
| In-line, Circulator, End suction, Split case, Vertical turbine, Base-mounted, Other, Unknown | `PumpType` (new)                                     | Pump schedules in an office building, a university chiller plant and a school's boiler and chiller plant |

Unit heaters and cabinet unit heaters go in `auc:FanCoilType` because they are fan-driven; `auc:ConvectionType` is for natural-convection units such as baseboards. BuildingSync has no pump type today. Pump schedules give either the casing type or only the mounting: one plant schedules every pump as base-mounted, and the other lists frame-mounted and in-line pumps, so `Base-mounted` is documented as the value to use when a schedule gives only the mounting.

## Implementation

Under `auc:FanApplication` (in `auc:FanSystemType`), add before `Other`:

```xml
<xs:enumeration value="Transfer"/>
<xs:enumeration value="Relief"/>
```

Under `auc:PumpApplication` (in `auc:PumpSystemType`), add before `Other`:

```xml
<xs:enumeration value="Heating Hot Water"/>
<xs:enumeration value="Heat Recovery"/>
<xs:enumeration value="Radiant"/>
```

Under `auc:FanCoilType`, add before `Other`:

```xml
<xs:enumeration value="Unit heater"/>
<xs:enumeration value="Cabinet unit heater"/>
```

Under `auc:ConvectionType`, add before `Other`:

```xml
<xs:enumeration value="Fin-tube radiation"/>
```

Under `auc:InstallationType` (in `auc:LightingSystemType`), add before `Other`:

```xml
<xs:enumeration value="Track"/>
<xs:enumeration value="Wall-mounted"/>
```

Under `auc:CommunicationProtocolDigitalType`, add before `Other`:

```xml
<xs:enumeration value="LoRaWAN"/>
```

In `auc:PumpSystemType`, insert the new element directly after `auc:PumpApplication`:

```xml
<xs:element name="PumpType" minOccurs="0">
  <xs:annotation>
    <xs:documentation>Physical type of pump.</xs:documentation>
  </xs:annotation>
  <xs:simpleType>
    <xs:restriction base="xs:string">
      <xs:enumeration value="In-line"/>
      <xs:enumeration value="Circulator"/>
      <xs:enumeration value="End suction"/>
      <xs:enumeration value="Split case"/>
      <xs:enumeration value="Vertical turbine"/>
      <xs:enumeration value="Base-mounted">
        <xs:annotation>
          <xs:documentation>Pump and motor mounted together on a base, such as a frame-mounted end-suction or split-case pump, where the schedule gives only the mounting.</xs:documentation>
        </xs:annotation>
      </xs:enumeration>
      <xs:enumeration value="Other"/>
      <xs:enumeration value="Unknown"/>
    </xs:restriction>
  </xs:simpleType>
</xs:element>
```

Example (synthetic values):

```xml
<auc:PumpSystem ID="PumpSystem-CHWP-1">
  <auc:PumpApplication>Chilled Water</auc:PumpApplication>
  <auc:PumpType>Base-mounted</auc:PumpType>
</auc:PumpSystem>
```

### Breaking changes

None. Adding enumeration values and optional elements is non-breaking (minor): all existing instance documents remain valid.

## References

- GitHub issue: #TBD (open the issue first and link it here)
- [Michigan State University, Bessey Hall chiller replacement drawings, project CP23031](https://ipf.msu.edu/sites/default/files/2023-10/CP23031_Drawings.pdf)
- [Massillon City Schools, East Elementary HVAC schedules, sheet M-501](https://mcgis.massillonohio.gov/archives/SitePlan/2023/Massillon%20City%20Schools/East%20side%20school/East%20Elem%20Drawings-%20July%20submission%20FINAL/Volume%202%20of%202/7%20-%20Mechanical/M-501%20-%20HVAC%20SCHEDULES.pdf)
