## Details
2026-Nov-11, 11:00-12:00 UTC, Webex

## Agenda
1. Comparing the latest instance with the [requirements in the Internal Reference Document](https://github.com/team-sx/iwxxm-sx/wiki/Implementation-Checklist--%E2%80%90-AMOIS-and-AMFIS):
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

   ### AMOIS
   | IWXXM element | Metadata | Description | (M)andatory / (O)ptional | Remark |
   | :- | :- | :- | :- | :- |
   | **`iwxxm:issueTime`** |  |  |  |  |
   | `iwxxm:issueTime/gml:TimeInstant` | (6) Issue Date and Time | Date (day, month, and year) and time (hour, minute, second in UTC) of publication of the information / data set | M |  |
   | **`iwxxm:originatingCentre`** | (1) Data Originator | Name of the authoritative source of information (the provider of the data) | M |  |
   | **`iwxxm:referenceLocation`** |  |  |  |  |
   | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:locationIndicatorICAO` | (2) Aerodrome Identifier | Aerodrome identifier ICAO code (published in ICAO Doc 7910) | M |  |
   | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:ARP/aixm:ElevatedPoint` | (3) Aerodrome Location | Official reference point of aerodrome in coordinates, ARP (REF. AIP AD 2.2.1) | M |  |
   | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:fieldElevation`<br>and<br>`iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:verticalDatum` | (4) Aerodrome Altitude | Official elevation of aerodrome in metres or feet (REF. AIP AD 2.2.3) | M |  |
   | `iwxxm:referenceLocation/aixm:AirportHeliport/../name` | (5) Full Official Aerodrome Name | Full official plain text name of aerodrome (published in ICAO Doc 7910) | O |  |
   | **`iwxxm:targetCoverage`** |  |  |  |  |
   | `iwxxm:targetCoverage/iwxxm:targetCoverageGeometry/iwxxm:ElevatedPoint` | (7) Coordinates of the Observation - when necessary and not included in standard metadata | Reference point of sensor and for manually observed parameters, location of weather station, in coordinates (WGS-84; as for aerodrome location) | M |  |
   | `iwxxm:targetCoverage/iwxxm:targetCoverageGeometry/iwxxm:ElevatedPoint/iwxxm:elevation` | (8) Sensor Altitude | Altitude of sensor for automatic observations in metres or feet. The same unit as with aerodrome elevation is to be used | O | `iwxxm/ElevatedPoint/iwxxm:elevation` is a mandatory element and a nilReason is required to be included if it is not provided |
   | `iwxxm:targetCoverage/iwxxm:targetCoverageCommonName` | (9) Local Name for the Observation or Sensor | Name of local sensor (i.e. RWY 27L TDZ and for any additional sensor sites e.g. well-known location name) | O |  |
   | **`iwxxm:phenomenonCategory`** |  |  |  | Always AMOIS |
   | **`iwxxm:phenomenonTime`** |  |  |  |  |
   | `iwxxm:phenomenonTime/gml:TimeInstant` | (12) Observation Date and Time | Date (day, month, and year) and time (hour, minute, and second in UTC) of the observed meteorological information | M |  |
   | **`iwxxm:phenomenon`** |  |  |  |  |
   | **`iwxxm:phenomenonProperty`** |  |  |  |  |
   | **`iwxxm:applicableAeronauticalFeature`** |  |  |  |  |
   | `iwxxm:applicableAeronauticalFeature/aixm:RunwayDirection/aixm:designator` | (10) Runway Identifier– when necessary | Identifier of the runway (e.g. RWY 27L and RWY 08R; for e.g. wind, visibility, RVR whenever sensors located along the runway) | M |  |
   | `iwxxm:applicableAeronauticalFeature/aixm:RunwayDirection/aixm:RunwayCentrelinePoint/aixm:role` | (11) Runway Section – when necessary | Runway section (TDZ, MID, END, e.g. for wind, visibility, RVR whenever sensors located along the runway) | M |  |

   Remaining requirement items to handle: (13) Information Source and (14) Observation update rate

   **Question 1:** As described in IRD _if the update rate is less than 30 minutes, some elements and requirements are not required_.  Do we need to indicate what is not required in the WxObject or let the user check against the document (e.g. AIP) themselves using (14) Observation update rate?  Ditto local agreements.  See [example](https://gist.github.com/blchoy/1ed6b65c913f119e1ba3ba7d3c66f0f2).

   **Question 2:** It is understood that _updates of up to 1 second are permissible_ for wind at least from the IRD.  Does it mean that WxObjects are generated at the indicated update rate, or it aggregates (e.g. in a time series) observations at the indicated update rate and then delivered at a different rate?  This affects the location of the update rate element, for example:

      ```
      <iwxxm:MeteorologicalFeature>
         ...
         <iwxxm:phenomenonProperty>
            ...
            <iwxxm:updateRate />
         </iwxxm:phenomenonProperty>
         <iwxxm:phenomenonProperty>
            ...
            <iwxxm:updateRate />
         </iwxxm:phenomenonProperty>
      </iwxxm:MeteorologicalFeature>
      ```
      OR
      ```
      <iwxxm:MeteorologicalFeature>
         ...
         <iwxxm:phenomenonProperty>
            ...
         </iwxxm:phenomenonProperty>
         <iwxxm:phenomenonProperty>
            ...
         </iwxxm:phenomenonProperty>
         <iwxxm:updateRate />
      </iwxxm:MeteorologicalFeature>
      ```

   ### AMFIS
   | IWXXM element | Metadata | Description | (M)andatory / (O)ptional | Remark |
   | :- | :- | :- | :- | :- |
   | **`iwxxm:issueTime`** | (h) Forecast Date and Time | Date (day, month, and year) and time (hour, minute, second in UTC) of publication of the information / data set | M |  |
   | `iwxxm:issueTime/gml:TimeInstant` | (i) Forecast Date and Time | Date (day, month, and year) and time (hour, minute, second in UTC) of publication of the information / data set | M |  |
   | **`iwxxm:originatingCentre`** | (a) Data Originator | Name of the authoritative source of information (the provider of the data) | M |  |
   | **`iwxxm:referenceLocation`** |  |  |  |  |
   | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:locationIndicatorICAO` | (b) Aerodrome Identifier | Aerodrome identifier ICAO code (published in ICAO Doc 7910) | M |  |
   | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:ARP/aixm:ElevatedPoint` | (c) Aerodrome Location | Official reference point of aerodrome in coordinates, ARP (REF. AIP AD 2.2.1) | M |  |
   | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:fieldElevation`<br>and<br>`iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:verticalDatum` | (d) Aerodrome Altitude | Official elevation of aerodrome in metres or feet (REF. AIP AD 2.2.3) | M |  |
   | `iwxxm:referenceLocation/aixm:AirportHeliport/../name` | (e) Full Official Aerodrome Name | Full official plain text name of aerodrome (published in ICAO Doc 7910) | O |  |
   | **`iwxxm:targetCoverage`** |  |  |  |  |
   | `iwxxm:targetCoverage/aixm:RunwayDirection/aixm:designator` | (f) Runway Identifier | Identifier of the aerodrome runway | O | Mandatory?  A target is required for forecast |
   | `iwxxm:targetCoverage/aixm:RunwayDirection/aixm:RunwayCentrelinePoint/aixm:role` | (g) Runway Section | Identifier of runway section (TDZ, MID, END) | O | Mandatory?  A target is required for forecast |
   | `iwxxm:targetCoverage/iwxxm:targetCoverageGeometry/iwxxm:ElevatedPoint` |  | A point |  | Not in IRD<br>Mandatory?  A target is required for forecast |
   | `iwxxm:targetCoverage/iwxxm:targetCoverageGeometry/iwxxm:ElevatedPoint/iwxxm:elevation` |  | A point |  | Not in IRD<br>Mandatory?  A target is required for forecast |
   | `iwxxm:targetCoverage/iwxxm:targetCoverageGeometry/iwxxm:ElevatedSurface` |  | An area (e.g. 8km from ARP) |  | Not in IRD<br>Mandatory?  A target is required for forecast |
   | `iwxxm:targetCoverage/iwxxm:targetCoverageGeometry/iwxxm:ElevatedSurface/iwxxm:elevation` |  | An area (e.g. 8km from ARP) |  | Not in IRD<br>Mandatory?  A target is required for forecast |
   | `iwxxm:targetCoverage/iwxxm:targetCoverageCommonName` |  |  |  | Not in IRD |
   | **`iwxxm:phenomenonCategory`** |  |  |  | Always AMFIS |
   | **`iwxxm:phenomenonTime`** |  |  |  |  |
   | **`iwxxm:phenomenon`** |  |  |  |  |
   | **`iwxxm:phenomenonProperty`** |  |  |  |  |

   Remaining requirement items to handle: (i) Validity Date / Time, (j) Forecast Horizon, (k) Forecast Update Rate, (l) Forecast Time Step, (m) Horizontal Extent of Elements and (q) Ceiling threshold

## Notes


## Decision and Action


## Next Meeting
2026-Nov-25, 11:00-12:00 UTC, Webex

## Attendees
## Attendees from TT-AvData, WG-MIE and WG-MRAD
| Name (Affiliation) | Attendance |
| :-: | :-: |
| Rosalind Lapsley (EUROCONTROL) |  |
| Dirk Zinkhan (DWD) |  |
| Svenja Koos (DWD) |  |
| Joonas Eklund (FMI) |  |
| Anu Lång (FMI) |  |
| Rauhala Mikko (FMI) |  |
| Ilkka Rinne (FMI) |  |
| Terhi Nikkanen (FMI) |  |
| Ashwin Naidu (BoM) |  |
| Patrick Desgagnes (NAVCAN) |  |
| Becky Kotten (FAA) |  |
| Tom Helms (FAA) |  |
| Michiko Ikeda (JMA) |  |
| Jan Korosi (IBL) |  |
| JJ Biel-Goebel (WISK) |  |
| Paul Hershberg (NOAA) |  |
| BL Choy (HKO) |  |
