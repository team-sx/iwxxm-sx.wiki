## Details
2026-Sep-16, 11:00-12:00 UTC, Webex

## Agenda
1. Recap of last discussion:
   * Updated iwxxm:MeteorologicalFeature making reference to a ROI:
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
   * ROI should refer to the location (or more specifically the observed coverage) where the observation is being made
   * Consumers are expected to decide which of these observations are applicable to their use case, but hints on the locations an observation is applicable (e.g. TDZ) may be useful?
   * AMOIS for an aerodrome is essentially a cluster of observations made at or in the vicinity of (i.e. having a **close** relationship with) an aerodrome.  Ditto for AMFIS.
   * There exist use cases where it is required to report a cluster of observations at a location at a significant distance from an aerodrome, but this cluster of observations are also related (but not so closely) to an aerodrome because _"flight crews make key operational decisions before continuing to one or more destination aerodromes"_
1. Possible representation (focus on the information, not the structure or naming)

   <img src="https://github.com/user-attachments/assets/abfae594-b25a-44d8-a4e1-37cea3043f37" width="75%"/>

   * Example 1: Wind observed near TDZ of a runway
      ```
      <iwxxm:MeteorologicalFeature>
         <iwxxm:phenomenonRegionOfInterest>   
            <iwxxm:phenomenonROICommonName />   <-- Name/handle of observation
            <iwxxm:phenomenonROIGeometry />   <-- Location of observation/measuring coverage of observation
         </iwxxm:phenomenonRegoinOfInterest>
         <iwxxm:phenomenonProperty />   <-- Actual observation
         <iwxxm:Reference />   <-- Reference aerodrome
         <iwxxm:AeronauticalFeature />   <-- Hints on application aeronautical features like runway section, etc.
      </iwxxm:MeteorologicalFeature>
      ```
   * Example 2: Ashwin's remote observation
      ```
      <iwxxm:MeteorologicalFeature>
         <iwxxm:phenomenonRegionOfInterest>   
            <iwxxm:phenomenonROICommonName />   <-- Name/handle of observation
            <iwxxm:phenomenonROIGeometry />   <-- Location of observation/measuring coverage of observation
         </iwxxm:phenomenonRegoinOfInterest>
         <iwxxm:phenomenonProperty />   <-- Actual observation
         <iwxxm:Reference />   <-- Reference location
         <iwxxm:Related />   <-- Related aerodrome
      </iwxxm:MeteorologicalFeature>
      ```
1. Checking with real-life example

   <img src="https://github.com/user-attachments/assets/0d33bb88-c8b7-4bc1-b525-2d502c1f74bb" width="85%"/>

   * Example 3: Wind observed at the centre of the aerodrome
      ```
      <iwxxm:MeteorologicalFeature>
         <iwxxm:phenomenonRegionOfInterest>   
            <iwxxm:phenomenonROICommonName>R2C</iwxxm:phenomenonROICommonName>
            <iwxxm:phenomenonROIGeometry>
               <iwxxm:ElevatedPoint />
            </iwxxm:phenomenonROIGeometry>
         </iwxxm:phenomenonRegoinOfInterest>
         <iwxxm:phenomenonProperty />   <-- Actual observation
         <iwxxm:Reference>VHHH</iwxxm:Reference>
         <iwxxm:AeronauticalFeature>VHHH, VHHH-RWY09C-MID, VHHH-RWY27C-MID</iwxxm:AeronauticalFeature>
      </iwxxm:MeteorologicalFeature>
      ```
   * Example 4: Wind observed at the upper right hand corner of the aerodrome (also served as the third in the list of aerodromes for VHHH)
      ```
      <iwxxm:MeteorologicalFeature>
         <iwxxm:phenomenonRegionOfInterest>   
            <iwxxm:phenomenonROICommonName>R3E</iwxxm:phenomenonROICommonName>
            <iwxxm:phenomenonROIGeometry>
               <iwxxm:ElevatedPoint />
            </iwxxm:phenomenonROIGeometry>
         </iwxxm:phenomenonRegoinOfInterest>
         <iwxxm:phenomenonProperty />   <-- Actual observation
         <iwxxm:Reference>VHHH</iwxxm:Reference>
         <iwxxm:AeronauticalFeature>VHHH (Priority 3), VHHH-RWY09L-END, VHHH-RWY27R-TDZ</iwxxm:AeronauticalFeature>
      </iwxxm:MeteorologicalFeature>
      ```
1. Discussion points:
   * Need for a name/handle for the observation
   * The way the aerodrome involved is referenced
   * The need to mention a related aerodrome (Ashwin's wish)
   * The need to give hints on applicable locations, and priority (if available)

## Notes (Draft)


## Decision and Action


## Next Meeting
30 Sep 2026

## Attendees
## Attendees from TT-AvData, WG-MIE and WG-MRAD
| Name (Affiliation) | Attendance |
| :-: | :-: |
| Rosalind Lapsley (EUROCONTROL) | X |
| Dirk Zinkhan (DWD) | X |
| Svenja Koos (DWD) |  |
| Joonas Eklund (FMI) | X |
| Anu Lång (FMI) |  |
| Rauhala Mikko (FMI) |  |
| Ilkka Rinne (FMI) | X |
| Terhi Nikkanen (FMI) |  |
| Ashwin Naidu (BoM) | X |
| Patrick Desgagnes (NAVCAN) | X |
| Tom Helms (FAA) | X |
| Michiko Ikeda (JMA) | X |
| Jan Korosi (IBL) | X |
| JJ Biel-Goebel (WISK) | X |
| Paul Hershberg (NOAA) |  |
| BL Choy (HKO) | X |
