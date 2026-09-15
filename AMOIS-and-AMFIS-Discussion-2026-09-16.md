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
1. Respective representation requirements
1. Checking with real-life example

   <img src="https://github.com/user-attachments/assets/0d33bb88-c8b7-4bc1-b525-2d502c1f74bb" width="75%"/>
1. Adopting OMS concepts in describing an observation (refering to [Ilkka's summary](https://github.com/team-sx/iwxxm-sx/wiki/Alignment-of-AMOIS-AMFIS-data-model-to-ISO-19156:2023-Observations,-measurements-and-samples-(OMS)-standard-concepts) again) as well as their adaption for forecast.

## Notes (for discussion at the meeting)


## Decision and Action


## Next Meeting
30 Sep 2026

## Attendees
## Attendees from TT-AvData, WG-MIE and WG-MRAD
| Name (Affiliation) | Attendance |
| :-: | :-: |
| Dirk Zinkhan (DWD) |  |
| Svenja Koos (DWD) |  |
| Joonas Eklund (FMI) |  |
| Anu Lång (FMI) |  |
| Rauhala Mikko (FMI) |  |
| Ilkka Rinne (FMI) |  |
| Terhi Nikkanen (FMI) |  |
| Ashwin Naidu (BoM) |  |
| Patric Desgagnes (NAVCAN) |  |
| Tom Helms (FAA) |  |
| Michiko Ikeda (JMA) |  |
| Jan Korosi (IBL) |  |
| JJ Biel-Goebel (WISK) |  |
| Paul Hershberg (NOAA) |  |
| BL Choy (HKO) | X |
