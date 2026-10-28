## Details
2026-Oct-28, 11:00-12:00 UTC, Webex

## Agenda
1. [Slides](https://github.com/user-attachments/files/34029774/METP.WG.WHL.1.SP.xxxx.6.en.Workshop_on_AMOIS_AMFIS-Guidance_from_TT-AvData.pptx) presented at the workshop in WG-WHL/1.
2. Topics for discussion in this meeting:
   * What are the keys used to retrieve "a cluster of WxObjects" for an aerodrome, and its implication to representing such cluster for a non-aerodrome location
   * Storage efficiency and table driven form of IWXXM (see [#36](https://github.com/team-sx/iwxxm-sx/discussions/36))
   * Issues regarding requirements resulting in dynamic element allocation (e.g. _"If minimum update rate of 1 hour or 30 minutes is used... a marked discontinuity is not necessary but may be reported based on local need."_)

## Notes
1. The latest look of an IWXXM instance for AMOIS and AMFIS is [here](https://gist.github.com/blchoy/1a3ee08a2e0a703eac9205ef6103bcb1).  Highlights include:
   * `iwxxm:referenceLocation` (previously named as `iwxxm:Reference`) is added to identify the aerodrome an observation or a forecast involves
   * `iwxxm:targetCoverage` (previously named as `iwxxm:phenomenonRegionOfInterest` is added to indicate the location of observation or forecast
   * `iwxxm:phenomenonBaseTime` in original `iwxxm:MeteorologicalFeature` is not used (comments welcomed)
   * `iwxxm:phenomenonGeometry` in original `iwxxm:MeteorologicalFeature` is not used since it refers to the physical dimension of the phenomenon itself, not the observed/forecast coverage
2. Sample [AMOIS](https://gist.github.com/blchoy/8ac90b1223614e4aeeca618cc43a531f) and [AMFIS](https://gist.github.com/blchoy/420ce5da19b1ccad3032c4560d53e75b) instances making reference to the [aerodrome layout](https://github.com/user-attachments/assets/0d33bb88-c8b7-4bc1-b525-2d502c1f74bb) in [Discussion on 2026-09-16](https://github.com/team-sx/iwxxm-sx/wiki/AMOIS-and-AMFIS-Discussion-2026-09-16)
   * Schematron rules will be used to fix the structure of an instance (e.g. aixm:AirportHeliport shall be used in `<iwxxm:referenceLocation>`
   * Once the structure has been fixed, the following key-value pairs can be used to identify observations and forecasts for an aerodrome:
      * Aerodrome involved: iwxxm:MeteorologicalFeature/iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:locationIndicatorICAO
      * AMOIS or AMFIS: iwxxm:MeteorologicalFeature/iwxxm:phenomenonCategory
      * Observation/forecast time: iwxxm:MeteorologicalFeature/iwxxm:phenomenonTime/gml:TimeInstant
      * Phenomenon: iwxxm:MeteorologicalFeature/iwxxm:phenomenon/@xlink:href

## Decision and Action


## Next Meeting
2026-Nov-11, 11:00-12:00 UTC, Webex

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
