# Add Current Cooling and Heating Efficiency Ratings

## Overview

This proposal:

- adds `IEER`, `SEER2`, `EER2`, and unit-qualified `IPLV` and `NPLV` values to `auc:AnnualCoolingEfficiencyUnits`;
- adds `HSPF2` to `auc:AnnualHeatingEfficiencyUnits`;
- adds an optional `auc:AdditionalCoolingEfficiencyRatings` list after each of the three references to `auc:AnnualCoolingEfficiencyUnits` (cooling sources, chillers and district chilled water), so that one piece of equipment can carry more than one cooling rating.

The change is non-breaking.

## Justification

Since January 1, 2023, federal efficiency standards for central air conditioners and heat pumps use the metrics SEER2, EER2 and HSPF2 (DOE). The BuildingSync lists stop at SEER, EER and HSPF, so current ratings are reported as `Other` or under the wrong metric. Larger commercial units are rated in IEER, which is also missing; the rooftop unit schedule in a large retail store's drawings gives IEER for all 13 units.

Chillers are rated at full load and at part load. A university chiller plant's schedule lists full-load kW/ton, IPLV and NPLV for each chiller. BuildingSync has no IPLV or NPLV, and each cooling source or chiller holds one `auc:AnnualCoolingEfficiencyValue`, so two of the three numbers cannot be recorded. Making the existing elements repeatable would change how existing tools read them, so this proposal adds a separate optional list whose entries reuse `auc:AnnualCoolingEfficiencyValue` and `auc:AnnualCoolingEfficiencyUnits`.

## Implementation

Under `auc:AnnualCoolingEfficiencyUnits`, add seven values before `Other`. Each IPLV and NPLV value specifies its physical unit independently of condenser type or other ratings: kW/ton or Btu/Wh (the units of EER).

```xml
<xs:element name="AnnualCoolingEfficiencyUnits">
  <xs:annotation>
    <xs:documentation>The measure used to quantify efficiency.</xs:documentation>
  </xs:annotation>
  <xs:simpleType>
    <xs:restriction base="xs:string">
      <xs:enumeration value="COP"/>
      <xs:enumeration value="EER"/>
      <xs:enumeration value="SEER"/>
      <xs:enumeration value="kW/ton"/>
      <xs:enumeration value="IEER"/>
      <xs:enumeration value="SEER2"/>
      <xs:enumeration value="EER2"/>
      <xs:enumeration value="IPLV (kW/ton)">
        <xs:annotation>
          <xs:documentation>Integrated part-load value of a chiller, as defined in AHRI Standard 550/590. (kW/ton)</xs:documentation>
        </xs:annotation>
      </xs:enumeration>
      <xs:enumeration value="IPLV (Btu/Wh)">
        <xs:annotation>
          <xs:documentation>Integrated part-load value of a chiller, as defined in AHRI Standard 550/590. (Btu/Wh)</xs:documentation>
        </xs:annotation>
      </xs:enumeration>
      <xs:enumeration value="NPLV (kW/ton)">
        <xs:annotation>
          <xs:documentation>Non-standard part-load value of a chiller at the project's design conditions, as defined in AHRI Standard 550/590. (kW/ton)</xs:documentation>
        </xs:annotation>
      </xs:enumeration>
      <xs:enumeration value="NPLV (Btu/Wh)">
        <xs:annotation>
          <xs:documentation>Non-standard part-load value of a chiller at the project's design conditions, as defined in AHRI Standard 550/590. (Btu/Wh)</xs:documentation>
        </xs:annotation>
      </xs:enumeration>
      <xs:enumeration value="Other"/>
    </xs:restriction>
  </xs:simpleType>
</xs:element>
```

Under `auc:AnnualHeatingEfficiencyUnits`, add one value before `Other`:

```xml
<xs:enumeration value="HSPF2"/>
```

Add the global element:

```xml
<xs:element name="AdditionalCoolingEfficiencyRatings">
  <xs:annotation>
    <xs:documentation>Further cooling efficiency ratings of the same equipment, such as part-load ratings (IEER, IPLV or NPLV) listed alongside a full-load rating. Record the primary rating in Annual Cooling Efficiency Value and Annual Cooling Efficiency Units.</xs:documentation>
  </xs:annotation>
  <xs:complexType>
    <xs:sequence>
      <xs:element name="AdditionalCoolingEfficiencyRating" maxOccurs="unbounded">
        <xs:annotation>
          <xs:documentation>One further cooling efficiency rating, as a value and the measure it is expressed in.</xs:documentation>
        </xs:annotation>
        <xs:complexType>
          <xs:sequence>
            <xs:element ref="auc:AnnualCoolingEfficiencyValue"/>
            <xs:element ref="auc:AnnualCoolingEfficiencyUnits"/>
          </xs:sequence>
        </xs:complexType>
      </xs:element>
    </xs:sequence>
  </xs:complexType>
</xs:element>
```

Insert this reference directly after `auc:AnnualCoolingEfficiencyUnits` in `auc:CoolingSource`, in `auc:Chiller` (in `auc:CoolingPlantType`) and in `auc:DistrictChilledWater` (in `auc:CoolingPlantType`):

```xml
<xs:element ref="auc:AdditionalCoolingEfficiencyRatings" minOccurs="0"/>
```

Example (synthetic values):

```xml
<auc:CoolingPlant ID="CoolingPlant-CH-1">
  <auc:Chiller>
    <auc:ChillerType>Vapor compression</auc:ChillerType>
    <auc:ChillerCompressorType>Centrifugal</auc:ChillerCompressorType>
    <auc:AnnualCoolingEfficiencyValue>0.56</auc:AnnualCoolingEfficiencyValue>
    <auc:AnnualCoolingEfficiencyUnits>kW/ton</auc:AnnualCoolingEfficiencyUnits>
    <auc:AdditionalCoolingEfficiencyRatings>
      <auc:AdditionalCoolingEfficiencyRating>
        <auc:AnnualCoolingEfficiencyValue>0.36</auc:AnnualCoolingEfficiencyValue>
        <auc:AnnualCoolingEfficiencyUnits>IPLV (kW/ton)</auc:AnnualCoolingEfficiencyUnits>
      </auc:AdditionalCoolingEfficiencyRating>
      <auc:AdditionalCoolingEfficiencyRating>
        <auc:AnnualCoolingEfficiencyValue>0.39</auc:AnnualCoolingEfficiencyValue>
        <auc:AnnualCoolingEfficiencyUnits>NPLV (kW/ton)</auc:AnnualCoolingEfficiencyUnits>
      </auc:AdditionalCoolingEfficiencyRating>
    </auc:AdditionalCoolingEfficiencyRatings>
    <auc:Capacity>300</auc:Capacity>
    <auc:CapacityUnits>Cooling ton</auc:CapacityUnits>
  </auc:Chiller>
  <auc:EquipmentID>CH-1</auc:EquipmentID>
</auc:CoolingPlant>
```

### Breaking changes

None. Adding enumeration values and optional elements is non-breaking (minor): all existing instance documents remain valid.

## References

- [U.S. Department of Energy, 2023 central air conditioner and heat pump standards FAQ](https://www1.eere.energy.gov/buildings/appliance_standards/pdfs/2023_CAC_Standards_FAQ_10-5-2022_Final.pdf)
- AHRI Standard 550/590 (I-P), for IPLV and NPLV
- [Michigan State University, Bessey Hall chiller replacement drawings, project CP23031](https://ipf.msu.edu/sites/default/files/2023-10/CP23031_Drawings.pdf)
