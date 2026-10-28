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
   * `iwxxm:targetCoverage/iwxxm:targetCoverageCommonName` is added to identify the coverage mentioned
   * `iwxxm:phenomenonBaseTime` in original `iwxxm:MeteorologicalFeature` is not used (comments welcomed)
   * `iwxxm:phenomenonGeometry` in original `iwxxm:MeteorologicalFeature` is not used since it refers to the physical dimension of the phenomenon itself, not the observed/forecast coverage
   * `iwxxm:applicableAeronauticalFeature` is added to serve as a hint where the observation or forecast is applicable
2. Sample [AMOIS](https://gist.github.com/blchoy/8ac90b1223614e4aeeca618cc43a531f) and [AMFIS](https://gist.github.com/blchoy/420ce5da19b1ccad3032c4560d53e75b) instances making reference to the [aerodrome layout](https://github.com/user-attachments/assets/0d33bb88-c8b7-4bc1-b525-2d502c1f74bb) in [Discussion on 2026-09-16](https://github.com/team-sx/iwxxm-sx/wiki/AMOIS-and-AMFIS-Discussion-2026-09-16)
   * Schematron rules will be used to fix the structure of an instance (e.g. aixm:AirportHeliport shall be used in `<iwxxm:referenceLocation>`
   * Once the structure has been fixed, the following key-value pairs can be used to identify observations and forecasts for an aerodrome:
      * Aerodrome involved: iwxxm:MeteorologicalFeature/iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:locationIndicatorICAO
      * AMOIS or AMFIS: iwxxm:MeteorologicalFeature/iwxxm:phenomenonCategory
      * Observation/forecast time: iwxxm:MeteorologicalFeature/iwxxm:phenomenonTime/gml:TimeInstant
      * (Optional) Phenomenon: iwxxm:MeteorologicalFeature/iwxxm:phenomenon/@xlink:href
        <img src="https://github.com/user-attachments/assets/8293d06e-cd15-4edc-9771-d157a625c845" />
   * Comparing with [OGC API - Environmental Data Retrieval Standard 1.1.0](https://docs.ogc.org/is/19-086r6/19-086r6.html), [OGC API - Environmental Data Retrieval - Part 2: Publish-Subscribe Workflow Standard](https://docs.ogc.org/is/23-057r1/23-057r1.html) and [MetOcean Profile for OGC API - Environmental Data Retrieval (draft)](https://docs.ogc.org/DRAFTS/26-027.html), filtering could be effectively implemented except time in which a time period may be required to be provided in a query to capture observations which may then be taken at different times
   * **Question:** How to conduct filtering with fine details (e.g. 10-minute mean Vs 2-minute mean, baseline forecast using change groups, etc.)
3. For observations and forecasts provided at a non-aerodrome location, the following changes have to be made:
   * `iwxxm:referenceLocation` can no longer use `aixm:AirportHeliport`.  `iwxxm:ElevatedPoint` may be an option
   * `iwxxm:phenomenonCategory` can no longer use AMOIS and AMFIS.  May be we can allow users to define their own categories through extension?
   * `iwxxm:applicableAeronauticalFeature` is not applicable
4. The examples on time series and probability distribution mentioned in the [last discussion](https://github.com/team-sx/iwxxm-sx/wiki/AMOIS-and-AMFIS-Discussion-2026-09-30) are effective representation in table driven form (i.e. variables and data points are separately described.  C.f. BUFR and GRIB).  It is fair enough if a phenomenon has multiple descriptors like wind (speed + direction).
   * **Question:** If we pack multiple phenomena into it then we are effectively creating a table driven collection?
5. **Question:** Is it necessary to indicate I am not going to provide marked discontinuity because I am updating at 30 minutes or 1 hour?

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
