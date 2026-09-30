## Details
2026-Sep-30, 11:00-12:00 UTC, Webex

## Agenda
1. Recap of last discussion:
   * Observation WxObject will indicate the location/coverage where the observation is made in ROI (a generic geospatial object)
   * Forecast WxObject will indicate the target location/coverage of the forecast in ROI (an AIXM object)
   * Producers may give hints which target location/coverage (an AIXM object) an observation WxObject is applicable, and if a target location/coverage has more than one applicable WxObject its priority for application
   * All observation and forecast WxObjects will make reference to an aerodrome (an AIXM AirportHeliport object).  In other words AMOIS and AMFIS are effectively clusters of observation and forecast WxObjects of an aerodrome
   * If the reference to an aerodrome can be relaxed (e.g. to a generic geospatial object), then it is possible to accommodate BoM and others' wish to use the same format for observations and forecasts made for a non-aeronautical location [This topic is beyond the scope of TT-AvData, but the technical approach to be taken will be shown below and hopefully it can shed some light for further discussions by other groups]
2. Topics for discussion in this meeting:
   * For AMOIS and AMFIS a schematron rule will be used to mandate the reference to be an AIXM AirportHeliport object:
      ```
      <iwxxm:MeteorologicalFeature>
         <gml:identifier ... />
         <iwxxm:phenomenonCategory>AMOIS</iwxxm:phenomenonCategory>   <-- This is the place to indicate the intention of the WxObject
         <iwxxm:phenomenonTime />
         <iwxxm:phenomenon />
         <iwxxm:phenomenonRegionOfInterest />
         <iwxxm:phenomenonProperty />
         <iwxxm:Reference />
      </iwxxm:MeteorologicalFeature>
      ```      
   * Can observations make outside the aerodrome boundary (e.g. weather buoy) be regarded as part of the aerodrome observations?  
 
## Notes


## Decision and Action
1. Wrap up for WG-WHL/1

## Next Meeting
Not scheduled.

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
| Tom Helms (FAA) |  |
| Michiko Ikeda (JMA) |  |
| Jan Korosi (IBL) |  |
| JJ Biel-Goebel (WISK) |  |
| Paul Hershberg (NOAA) |  |
| BL Choy (HKO) |  |
