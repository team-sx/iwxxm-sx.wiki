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
   * `iwxxm:phenomenonBaseTime` in original `iwxxm:MeteorologicalFeature` is not used **(there was no specific views during discussion)**
   * `iwxxm:phenomenonGeometry` in original `iwxxm:MeteorologicalFeature` is not used since it refers to the physical dimension of the phenomenon itself, not the observed/forecast coverage
   * `iwxxm:applicableAeronauticalFeature` is added to serve as a hint where the observation or forecast is applicable
2. Sample [AMOIS](https://gist.github.com/blchoy/8ac90b1223614e4aeeca618cc43a531f) and [AMFIS](https://gist.github.com/blchoy/420ce5da19b1ccad3032c4560d53e75b) instances making reference to the [aerodrome layout](https://github.com/user-attachments/assets/0d33bb88-c8b7-4bc1-b525-2d502c1f74bb) in [Discussion on 2026-09-16](https://github.com/team-sx/iwxxm-sx/wiki/AMOIS-and-AMFIS-Discussion-2026-09-16)
   * Schematron rules will be used to fix the structure of an instance (e.g. aixm:AirportHeliport shall be used in `<iwxxm:referenceLocation>`
   * Once the structure has been fixed, the following key-value pairs can be used to identify observations and forecasts for an aerodrome:
      * Aerodrome involved: `iwxxm:MeteorologicalFeature/iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:locationIndicatorICAO`
      * AMOIS or AMFIS: `iwxxm:MeteorologicalFeature/iwxxm:phenomenonCategory`
      * Observation/forecast time: `iwxxm:MeteorologicalFeature/iwxxm:phenomenonTime/gml:TimeInstant`
      * (Optional) Phenomenon: `iwxxm:MeteorologicalFeature/iwxxm:phenomenon/@xlink:href`
        <img src="https://github.com/user-attachments/assets/8293d06e-cd15-4edc-9771-d157a625c845" />
   * [Post meeting note: I just noticed that the attributes `iwxxm:reportStatus` and `iwxxm:permissibleUsage` are only resided in `iwxxm:MeteorologicalFeatureCollection`.  Therefore there will be a need to update the model to also include these in `iwxxm:MeteorologicalFeature`]
   * Comparing with [OGC API - Environmental Data Retrieval Standard 1.1.0](https://docs.ogc.org/is/19-086r6/19-086r6.html), [OGC API - Environmental Data Retrieval - Part 2: Publish-Subscribe Workflow Standard](https://docs.ogc.org/is/23-057r1/23-057r1.html) and [MetOcean Profile for OGC API - Environmental Data Retrieval (draft)](https://docs.ogc.org/DRAFTS/26-027.html), filtering could be effectively implemented except time in which a time period may be required to be provided in a query to capture observations which may then be taken at different times
   * **Discussion 1:** MRAD's original thought was that when a query is submitted and time is not specified the API should return the latest objects, yet according to the EDR specifications it will return all available objects irrespective of time?  While the EDR specifications says it all, it might be worth mentioning retrieval examples in guidance to help users understand what can be expected in a retrieval
   * **Discussion 2:** There were discussions on whether there is a need for AMFIS to have baseline forecasts using change groups when we still have IWXXM TAF.  This is not the primary concern for schema design.  What needs to be clarify is whether we need to introduce metadata to discriminate these baseline forecasts from hourly forecasts in an API retrieval.  There is no harm to retrieve both though
   * **Discussion 3:** It would be useful to filter with attributes to observed and forecast values like averaging period.  We will need to take a deeper look to make sure that the xpath involved is stable for filtering
   * **Discussion 4:** MRAD anticipates that the kind of resources (observations and forecasts) and their specifications will be documented in APIs, which led to further discussions on whether (1) there is a need to provide nil reports when data is temporary unavailable, as well as (2) EDR's support to resource discovery and management.  For (1) the operational aspect is out-of-scope for this meeting, unless nil report is required to provide information of the last available data.  Ditto for (2)
3. For observations and forecasts provided at a non-aerodrome location, the following changes have to be made:
   * `iwxxm:referenceLocation` can no longer use `aixm:AirportHeliport`.  `iwxxm:ElevatedPoint` may be an option
   * `iwxxm:phenomenonCategory` can no longer use AMOIS and AMFIS.  May be we can allow users to define their own categories through extension?
   * `iwxxm:applicableAeronauticalFeature` is not applicable
   * **Discussion 5:** A separate discussion will be made with BoM to confirm this is what they want before submitting 
4. The examples on time series and probability distribution mentioned in the [last discussion](https://github.com/team-sx/iwxxm-sx/wiki/AMOIS-and-AMFIS-Discussion-2026-09-30) are effective representation in table driven form (i.e. variables and data points are separately described.  C.f. BUFR and GRIB).  It is fair enough if a phenomenon has multiple descriptors like wind (speed + direction).
   * **Discussion 6:** It is understood that MRAD anticipates producers to produce per parameter data sets so that the consumers can choose what they need.  The original intention for incorporating time series and probabilistic information is to facilitate the provision of hourly forecasts in AMFIS, albeit in some situations there may be a wish to also provide supplementary raw data time series for calculating the single 2-minute mean wind AMOIS report.  As far as we understand producers are not expected to produce a time series with past 2-minute mean wind reports.  Following this MRAD thought producers are not expected to produce data files with multiple parameters in the same way as IWXXM METAR and TAF.  Having said that, for tier 2 operations, it is still possible for APIs to do the consolidation and provide a single data file for downstream applications like dashboard.  It is not clear if IWXXM needs to support such operations at this moment
5. The discussion on addressing the representation of conditional provision of parameters was postponed to the next meeting.

## Decision and Action
1. Dirk has kindly agreed to find out if experts working on EDR can share their views whether existing EDR implementations can support resource discovery and management.

## Next Meeting
2026-Nov-11, 11:00-12:00 UTC, Webex

## Attendees
## Attendees from TT-AvData, WG-MIE and WG-MRAD
| Name (Affiliation) | Attendance |
| :-: | :-: |
| Rosalind Lapsley (EUROCONTROL) |  |
| Dirk Zinkhan (DWD) | X |
| Svenja Koos (DWD) | X |
| Joonas Eklund (FMI) |  |
| Anu Lång (FMI) |  |
| Rauhala Mikko (FMI) |  |
| Ilkka Rinne (FMI) |  |
| Terhi Nikkanen (FMI) |  |
| Ashwin Naidu (BoM) |  |
| Patrick Desgagnes (NAVCAN) | X |
| Becky Kotten (FAA) |  |
| Tom Helms (FAA) | X |
| Michiko Ikeda (JMA) | X |
| Jan Korosi (IBL) | X |
| JJ Biel-Goebel (WISK) |  |
| Paul Hershberg (NOAA) |  |
| BL Choy (HKO) | X |
