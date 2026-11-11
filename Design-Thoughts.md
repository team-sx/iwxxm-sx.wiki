This page lists out thoughts regarding the design of IWXXM-SX.  There is no guarantee that these thoughts will be implemented in the information model.

* Enhancements to the humble WxObject is as below:
   ```diff
   <iwxxm:MeteorologicalFeature>
     <gml:identifier />
     <iwxxm:issueTime />
     <iwxxm:originatingCentre />
   + <iwxxm:referenceLocation />   <-- New
   + <iwxxm:targetCoverage />   <-- New
   - <iwxxm:phenomenonBaseTime>   <-- Not used
     <iwxxm:phenomenonCategory />
     <iwxxm:phenomenonTime />
     <iwxxm:phenomenon />
   - <iwxxm:phenomenonGeometry />   <-- Not used
     <iwxxm:phenomenonProperty />
   + <iwxxm:applicableAeronauticalFeature />   <-- New
   </iwxxm:MeteorologicalFeature>
   ```
* `iwxxm:targetCoverage` could have the following structure:
   ```
   <iwxxm:targetCoverage>
      <iwxxm:targetCoverageCommonName>R2C</iwxxm:targetCoverageCommonName>   <-- This is optional
      <iwxxm:targetCoverageGeometry />   <-- This is mandatory
      <iwxxm:targetCoverageReference xlink:href="http://location-of-some-online-resources"/>   <-- This is optional
   </iwxxm:targetCoverage>
   ```

-----

### Implementation

* Implementation Checklist - [AMOIS](https://github.com/team-sx/iwxxm-sx/wiki/Implementation-Checklist--%E2%80%90-AMOIS) and [AMFIS](https://github.com/team-sx/iwxxm-sx/wiki/Implementation-Checklist--%E2%80%90-AMFIS) (Updated 11 Nov 2026)

-----

### Key-value pairs can be used to identify observations and forecasts for an aerodrome:

<img src="https://github.com/user-attachments/assets/8293d06e-cd15-4edc-9771-d157a625c845" width="75%"/>

* Aerodrome involved: iwxxm:MeteorologicalFeature/iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:locationIndicatorICAO
* AMOIS or AMFIS: iwxxm:MeteorologicalFeature/iwxxm:phenomenonCategory
* Observation/forecast time: iwxxm:MeteorologicalFeature/iwxxm:phenomenonTime/gml:TimeInstant

-----

### Current understanding of MRADs' view regarding roles of producers, service providers and consumers

* Producers are expected to produce per parameter data sets so that consumers can choose what they need
* Producers are not expected to produce data files with multiple parameters in the same way as IWXXM METAR and TAF
* Tier 1 service providers are supposed to provide retrieval services from the per parameter data sets to the consumer
* Tier 2 service providers may process data in the data sets before dissemination.  If the output involves only consolidation of data from per parameter data sets and it requires to be transported in IWXXM the table driven form may be useful.  However there is no such requirement at the moment
* The original intention for incorporating time series and probabilistic information is to facilitate the provision of hourly forecasts in AMFIS, albeit in some situations there may be a wish to also provide supplementary raw data time series for calculating the single 2-minute mean wind AMOIS report for example
* As far as we know producers are not expected to produce a time series with past 2-minute mean wind reports

-----

### Some thoughts on transition from METAR and TAF to AMOIS and AMFIS

* A METAR or TAF is a message with multiple meteorological parameters.  Metadata which is applicable across these parameters is being grouped together to form part of the message envelope:  

| METAR/SPECI | TAF |
| :-: | :-: |
| <img src="https://github.com/user-attachments/assets/c3ea9abd-c11d-4bf8-8d87-f91025cc2aac" /> | <img src="https://github.com/user-attachments/assets/eecc1cfd-c748-46d3-a376-fe583cb67fc2" />|

* In the new WxObject design, to make `iwxxm:MeteorologicalFeature` a standalone object that can be utilised without the `iwxxm:MeteorologicalFeatureCollection` envelope, the former has to carry crucial metadata which may also exist in the envelope to support independent exchange and consumption.

* Under the context of AMOIS, the concept of providing inferred meteorological conditions to certain regions (e.g. aeronautical features like TDZ) is no longer applicable.  Instead, observations made by sensors and human observers will be provided and the target coverage will be the location of the observation or under certain circumstances the measuring volume.

* While it is understood that the role of identifying which observation can be used as representative condition(s) within an aeronautical feature (e.g. TDZ) rest with the consumers, there are thoughts that the producers should have a better knowledge on this mapping.  Hints may be provided by producers on this mapping and if the mapping is not one-to-one the suggested priority of assignment.

* For AMFIS, the target coverage will continue to be aeronautical features.

* Even though without an envelope, the name of an aerodrome still serve as a handle to all observations and forecasts made for the aerodrome.  This concept of a cluster of observations for a named aerodrome may be able to apply in other places like a remote location; all we need to do is to replace all aerodrome specific nomenclatures with those relevant to the remote location.  While naming of aerodromes is handled by ICAO, the naming of remote locations is likely to be local and guidance on establishing a mechanism for discovering, managing and announcing may be required.

* There are two ways to retrieve observations from an information service: Use of common names (which is then more human friendly) and machine readable handles (like UUIDs which is not supposed to be handled by human).  The following is an interaction diagram of the latter:
<img src="https://github.com/user-attachments/assets/709bf3da-cb48-4452-a807-d237433cb15b" />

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