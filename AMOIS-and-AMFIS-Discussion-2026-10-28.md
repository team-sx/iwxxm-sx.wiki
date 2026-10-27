## Details
2026-Oct-28, 11:00-12:00 UTC, Webex

## Agenda
1. [Slides](https://github.com/user-attachments/files/34029774/METP.WG.WHL.1.SP.xxxx.6.en.Workshop_on_AMOIS_AMFIS-Guidance_from_TT-AvData.pptx) presented at the workshop in WG-WHL/1.
2. Topics for discussion in this meeting:
   * What are the keys used to retrieve "a cluster of WxObjects" for an aerodrome, and its implication to representing such cluster for a non-aerodrome location
   * Storage efficiency and table driven form of IWXXM (see [#36](https://github.com/team-sx/iwxxm-sx/discussions/36))
   * Issues regarding requirements resulting in dynamic element allocation (e.g. _"If minimum update rate of 1 hour or 30 minutes is used... a marked discontinuity is not necessary but may be reported based on local need."_)

## Notes
1. Our humble WxObject once again:
   ```
   <iwxxm:MeteorologicalFeature>
      <gml:identifier ... />
      <iwxxm:phenomenonCategory />
      <iwxxm:phenomenonTime />
      <iwxxm:phenomenon />
      <iwxxm:phenomenonRegionOfInterest />
      <iwxxm:phenomenonProperty />
      <iwxxm:Reference />
   </iwxxm:MeteorologicalFeature>
   ```
   To receive/retrieve AMOIS WxObjects from a MQ/an API, one will need to specify the following filters:
   * iwxxm:phenomenonCategory = AMOIS
   * iwxxm:phenomenonTime/gml:TimeInstant = Time, or a time range to cater for phenomena observed at different times
   * iwxxm:phenomenon = Not specified for all available phenomena, or one of the code list entries in http://codes.wmo.int/iwxxm/amois/phenomenon
   * iwxxm:Reference/aixm:AirportHeliport/aixm:locationindicatorICAO = VHHH

   To receive/retrieve AMFIS WxObjects from a MQ/an API, one will need to specify the following filters:
   * iwxxm:phenomenonCategory = AMFIS
   * iwxxm:phenomenonTime/gml:TimePeriod = A time range to cater for phenomena observed at different times
   * iwxxm:phenomenon = Not specified for all available phenomena, or one of the code list entries in http://codes.wmo.int/iwxxm/amois/phenomenon
   * iwxxm:Reference/aixm:AirportHeliport/aixm:locationindicatorICAO = VHHH

   For WxObject cluster of a remote location, the filters may well be:
   * iwxxm:phenomenonCategory = ????   <-- The representation as well as vocabulary is controlled by IWXXM schema.  Could be a user defined extension.
   * iwxxm:phenomenonTime/gml:TimePeriod = A time range to cater for phenomena observed at different times
   * iwxxm:phenomenon = Not specified for all available phenomena, or one of the code list entries in http://codes.wmo.int/iwxxm/amois/phenomenon
   * iwxxm:Reference/???? = ????   <-- The representation is controlled by IWXXM schematron.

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
