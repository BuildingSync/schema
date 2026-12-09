# Add Refrigerants, RefrigerantCharge and ReceiverCapacity

## Overview

This proposal:

- adds ten values to `auc:Refrigerant`: `R32`, `R407f`, `R448a`, `R449a`, `R454a`, `R454b`, `R454c`, `R507a`, `R513a` and `R1234ze`, spelled like the existing `R410a`;
- adds an optional `auc:RefrigerantCharge` (lb) after each of the four references to `auc:Refrigerant`: DX cooling sources, chillers, heat-pump water heaters and central refrigeration systems;
- adds an optional `auc:ReceiverCapacity` (lb) to `auc:CentralRefrigerationSystem`.

The change is non-breaking.

## Justification

The refrigerant list is missing the refrigerants in current equipment:

- Most major manufacturers have moved new air-conditioning equipment from R-410A to R-454B (EPA). R-32, R-513A and R-1234ze are missing too.
- A large retail store's refrigeration uses R-449A, and a supercenter's condensing units use R-448A.
- Current supermarket refrigeration systems are offered on R-407F and R-507A (Hussmann catalog), and new display cases list the A2L refrigerants R-454A and R-454C (Hussmann data sheet).

Refrigerant charge has no element. The retail store's drawings give refrigerant charge in 10 places and receiver capacity in 5; a school kitchen's walk-in condensing unit schedule gives receiver capacity, and a supercenter's refrigeration schedule has a field for estimated charge. Refrigerant management and greenhouse-gas reporting track charge per system. The existing `auc:RefrigerantChargeFactor` is a performance fraction, not a charge, and is unchanged.

## Implementation

Under `auc:Refrigerant`, add ten values before `Other`:

```xml
<xs:element name="Refrigerant">
  <xs:annotation>
    <xs:documentation>The type of refrigerant used in the system.</xs:documentation>
  </xs:annotation>
  <xs:simpleType>
    <xs:restriction base="xs:string">
      <xs:enumeration value="R134a"/>
      <xs:enumeration value="R123"/>
      <xs:enumeration value="R22"/>
      <xs:enumeration value="R290"/>
      <xs:enumeration value="R401a"/>
      <xs:enumeration value="R404a"/>
      <xs:enumeration value="R407a"/>
      <xs:enumeration value="R407c"/>
      <xs:enumeration value="R408a"/>
      <xs:enumeration value="R409a"/>
      <xs:enumeration value="R410a"/>
      <xs:enumeration value="R500"/>
      <xs:enumeration value="R502"/>
      <xs:enumeration value="R600a"/>
      <xs:enumeration value="R744"/>
      <xs:enumeration value="R717"/>
      <xs:enumeration value="R718"/>
      <xs:enumeration value="R32"/>
      <xs:enumeration value="R407f"/>
      <xs:enumeration value="R448a"/>
      <xs:enumeration value="R449a"/>
      <xs:enumeration value="R454a"/>
      <xs:enumeration value="R454b"/>
      <xs:enumeration value="R454c"/>
      <xs:enumeration value="R507a"/>
      <xs:enumeration value="R513a"/>
      <xs:enumeration value="R1234ze"/>
      <xs:enumeration value="Other"/>
      <xs:enumeration value="Unknown"/>
    </xs:restriction>
  </xs:simpleType>
</xs:element>
```

Add the global elements:

```xml
<xs:element name="RefrigerantCharge">
  <xs:annotation>
    <xs:documentation>Total refrigerant charge of the system, including field-installed piping where listed. (lb)</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:simpleContent>
      <xs:extension base="xs:decimal">
        <xs:attribute ref="auc:Source"/>
      </xs:extension>
    </xs:simpleContent>
  </xs:complexType>
</xs:element>
<xs:element name="ReceiverCapacity">
  <xs:annotation>
    <xs:documentation>Refrigerant storage capacity of the liquid receiver. (lb)</xs:documentation>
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

Insert `auc:RefrigerantCharge` directly after each of the four `auc:Refrigerant` references, in `auc:DX` (in `auc:CoolingSource`), `auc:Chiller` (in `auc:CoolingPlantType`), `auc:HeatPump` (in the indirect tank heating source of `auc:DomesticHotWaterSystemType`) and `auc:CentralRefrigerationSystem` (in `auc:RefrigerationSystemType`). In `auc:CentralRefrigerationSystem`, insert `auc:ReceiverCapacity` after it.

```xml
<xs:element ref="auc:RefrigerantCharge" minOccurs="0"/>
<xs:element ref="auc:ReceiverCapacity" minOccurs="0"/>
```

Not included: a refrigerant safety class element, because the class follows from the refrigerant under ASHRAE Standard 34; and leak detection settings.

Example (synthetic values):

```xml
<auc:RefrigerationSystem ID="RefrigerationSystem-Rack-A">
  <auc:RefrigerationSystemCategory>
    <auc:CentralRefrigerationSystem>
      <auc:Refrigerant>R449a</auc:Refrigerant>
      <auc:RefrigerantCharge auc:Source="Drawings">950</auc:RefrigerantCharge>
      <auc:ReceiverCapacity auc:Source="Drawings">1200</auc:ReceiverCapacity>
    </auc:CentralRefrigerationSystem>
  </auc:RefrigerationSystemCategory>
</auc:RefrigerationSystem>
```

### Breaking changes

None. Adding enumeration values and optional elements is non-breaking (minor): all existing instance documents remain valid.

## References

- GitHub issue: #TBD (open the issue first and link it here)
- [U.S. EPA, Technology Transitions reconsideration proposal fact sheet, September 2025](https://www.epa.gov/system/files/documents/2025-09/sept-2025-technology-transitions-reconsideration-proposal-fact-sheet.pdf)
- [Hussmann, Mini Outdoor Systems and Krack catalog](https://www.hussmann.com/ns/Documents/Mini_Outdoor_Systems_and_Krack_Catalog.pdf)
- [Hussmann, ID5NL display case data sheet](https://www.hussmann.com/ns/Data_Sheets/DS_ID5NL_0541490_EN.pdf)
- [City of Everett, Washington, supercenter refrigeration schedules in the public permit records](https://lfportal.everettwa.gov/WebLink/0/doc/1949476/Page176.aspx)
- [Lake Local Schools, new elementary school kitchen equipment bid drawings](https://www.lakeschools.org/Downloads/106986_Lake%20ES-%20Kitchen%20Equipment%20-%20Bid%20Drawings.pdf)
