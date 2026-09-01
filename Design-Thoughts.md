This page lists out thoughts regarding the design of IWXXM-SX.  There is no guarantee that these thoughts will be implemented in the information model.

* Enhancements to the humble WxObject with the introduction of a new "Region of Interest" element to describe (sensor) sampling or representative space:
   ```
   <iwxxm:MeteorologicalFeature>
      <gml:identifier ... />
      <iwxxm:phenomenonCategory />
      <iwxxm:phenomenonTime />
      <iwxxm:phenomenon />
      <iwxxm:phenomenonRegionOfInterest />
      <iwxxm:phenomenonProperty />
   </iwxxm:MeteorologicalFeature>
   ```
* `iwxxm:phenomenonRegionOfInterest` could have the following structure:
   ```
   <iwxxm:phenomenonRegionOfInterest>
      <iwxxm:phenomenonROIType xlink:href:"http://codes.wmo.int/iwxxm/ROIType/Aerodrome" />   <-- Alternatively it could be of enumeration type
      <iwxxm:phenomenonROICommonName>VHHH</iwxxm:phenomenonROICommonName>
      <iwxxm:phenomenonROIGeometry />
      <iwxxm:phenomenonROIReference>http://location-of-some-online-resources</iwxxm:phenomenonROIReference>
      <iwxxm:phenomenonROISubtype>
         <iwxxm:phenomenonROIType xlink:href:"http://codes.wmo.int/iwxxm/ROIType/Runway" />
         <iwxxm:phenomenonROICommonName>RWY25</iwxxm:phenomenonROICommonName>
         <iwxxm:phenomenonROIGeometry />
         <iwxxm:phenomenonROIReference>http://location-of-some-online-resources</iwxxm:phenomenonROIReference>
      </iwxxm:phenomenonROISubytpe>
         <iwxxm:phenomenonROISubtype>
            <iwxxm:phenomenonROIType xlink:href:"http://codes.wmo.int/iwxxm/ROIType/Runway_Section" />
            <iwxxm:phenomenonROICommonName>TDZ</iwxxm:phenomenonROICommonName>
            <iwxxm:phenomenonROIGeometry />
            <iwxxm:phenomenonROIReference>http://location-of-some-online-resources</iwxxm:phenomenonROIReference>
         </iwxxm:phenomenonROISubytpe>
      </iwxxm:phenonemonROISubtype>
   </iwxxm:phenomenonRegionOfInterest>
   ```
-----

### Items under consideration

* Keys to AIXM aeronautical objects and WMO sensor objects to be used in `iwxxm:phenomenonRegionOfInterest`
   * Reference UML classes:
      * aixm:AirportHeliport (see [UML diagram](https://aixm.aero/sites/default/files/imce/AIXM511HTML/AIXM/Diagram_AirportHeliport.html))
      * aixm:Airspace (see [UML diagram](https://aixm.aero/sites/default/files/imce/AIXM511HTML/AIXM/Diagram_AirspaceFeature.html))
      * aixm:Runway (see [UML diagram](https://aixm.aero/sites/default/files/imce/AIXM511HTML/AIXM/Diagram_Runway.html))
      * WMO WIGOS Metadata Standard (see [document](https://library.wmo.int/records/item/55626-wigos-metadata-standard))
      * WMO First Mile Data Guide (see [repository](https://github.com/wmo-im/first-mile-guide/tree/main))

-----

### Older thoughts to be incorporated

* Regarding MET parameter representation:
    * [ ] There is no known use case on user consolidation of primitive data (e.g. 120 1-second data used to calculate the 2-minute mean) (See [2024 Jan 23 discussion](https://github.com/team-sx/iwxxm-sx/wiki/Aerodrome-MET-Observation-and-Forecast-Discussion-2024-Jan-23))
    * [ ] Data points on a time series may have variable time intervals (See [2024 Jan 23 discussion](https://github.com/team-sx/iwxxm-sx/wiki/Aerodrome-MET-Observation-and-Forecast-Discussion-2024-Jan-23))
    * [ ] In addition to a data point, supplementary data may be provided for consumers to obtain further insights regarding the data point (e.g. A 2-minute-mean wind and the 1-second data used in the calculation.  A probability on exceeding certain threshold/range of values within certain confidence level and the CDF/PDF used in the calculation) (See [2024 Feb 28 discussion](https://github.com/team-sx/iwxxm-sx/wiki/Aerodrome-MET-Observation-and-Forecast-Discussion-2024-Feb-28))

* Regarding information model design:
    * [ ] External schemas are likely to be self-contained, though direct use may bring in redundant features.  Using their primitive features to build local features may better suit our use cases and maintain interoperability (See [2024 Jan 23 discussion](https://github.com/team-sx/iwxxm-sx/wiki/Aerodrome-MET-Observation-and-Forecast-Discussion-2024-Jan-23))

* Regarding information model implementation:
    * [ ] While the aviation community is still using (and continues planing to use) XML for information exchange, the Open Spatial Consortium (OGC) has not been creating XML schemas for their information models recently.  Holding on to XML technologies, without considering alternatives like JSON in parallel, is risky, because the tool support and technical skills for producing and using XML is bound to decline as XML-based data exchange gradually transitions from mainstream to niche.  Considerations will have to be made in developing IWXXM-SX that facilitates implementation in different formats like JSON (See [2024 Feb 16](https://github.com/team-sx/iwxxm-sx/wiki/Aerodrome-MET-Observation-and-Forecast-Discussion-2024-Feb-16) and [2024 Feb 28](https://github.com/team-sx/iwxxm-sx/wiki/Aerodrome-MET-Observation-and-Forecast-Discussion-2024-Feb-28) discussions)

* Regarding information services to be supported: