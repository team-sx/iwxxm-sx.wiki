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

### Some thoughts from AMOIS and AMFIS

* We can see the concept of ROI being applied in different aspects.  In an observation (sensor measurement or human observation) it is related to the measuring volume (likely homogeneous and represented by a single set of parameters) or observation range (homogeneous or inhomogeneous, the latter example include prevailing visibility or weather observations (inhomogeneous property consolidated into a single parameter)).  A forecast ROI is pretty similar to an observation ROI, but it can be a single point or a 3 dimensional space represented by grids/vector enclosures.  From a users' perspective ROI is the space he/she operates/occupies/is being affected (e.g. TDZ, or 10 minutes of flying time in a moving aircraft).
* In AMOIS the use of a space with representative weather conditions inferred by observations within or nearby the space is no longer adopted.  Instead, AMOIS is effectively a cluster of observations for an aerodrome.  With suitable metadata (for example locations of observation ROI to be made available in AIPs) the users or their service providers should be able to correlate such observations with their operational ROIs.
* This concept of a cluster of observations for a named location may be able to apply in other places like a remote location from an aerodrome.  All we need to do is to replace all aerodrome specific nomenclatures with those relevant to the remote location.  But this should be outside the scope of Aerodrome-MOIS.
* To facilitate retrieval of observations for an aerodromes from an information service common names may be required for each of the sensors, as well as locations if their actual coordinates are not disclosed on AIP.  While these local common names should be controlled by States/local aerodrome authorities, they may need to comply with certain requirements in order to be able to use in APIs and MQs which should be included in the MET-SWIM implementation plan.
* From this point I will try to use observation ROI, forecast ROI and operational ROI to identify the ROIs for the 3 use cases.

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