## This document
Updated on 10 Nov 2026

## Source
Internal Reference Document - AMOIS and AMFIS (Version 1.1.  Updated on 28 Aug 2026)

## AMOIS
Each observation will include standard metadata as follows (The first 3 columns are copied from the document):
| Metadata | Description | (M)andatory / (O)ptional | Key | Remark |
| :- | :- | :-: | :- | :- |
| (1) Data Originator | Name of the authoritative source of information (the provider of the data) | M | `iwxxm:originatingCentre` |  |
| (2) Aerodrome Identifier | Aerodrome identifier ICAO code (published in ICAO Doc 7910) | M | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:locationIndicatorICAO` |  |
| (3) Aerodrome Location | Official reference point of aerodrome in coordinates, ARP (REF. AIP AD 2.2.1) | M | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:ARP/aixm:ElevatedPoint` |  |
| (4) Aerodrome Altitude | Official elevation of aerodrome in metres or feet (REF. AIP AD 2.2.3) | M | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:fieldElevation`<br>and<br>`iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:verticalDatum` |  |
| (5) Full Official Aerodrome Name | Full official plain text name of aerodrome (published in ICAO Doc 7910) | O | `iwxxm:referenceLocation/aixm:AirportHeliport/../name` |  |
| (6) Issue Date and Time | Date (day, month, and year) and time (hour, minute, second in UTC) of publication of the information / data set | M | `iwxxm:issueTime/gml:TimeInstant` |  |

For each parameter being observed, or each sensor, the following information will be provided as metadata (The first 3 columns are copied from the document):
| Metadata | Description | (M)andatory / (O)ptional | Key | Remark |
| :- | :- | :-: | :- | :- |
| (7) Coordinates of the Observation - when necessary and not included in standard metadata | Reference point of sensor and for manually observed parameters, location of weather station, in coordinates (WGS-84; as for aerodrome location) | M | `iwxxm:targetCoverage/iwxxm:targetCoverageGeometry/iwxxm:ElevatedPoint` | This is the only place for coordinates of observation and "when necessary and not included in standard metadata" is irrelevant |
| (8) Sensor Altitude | Altitude of sensor for automatic observations in metres or feet. The same unit as with aerodrome elevation is to be used | O | `iwxxm:targetCoverage/iwxxm:targetCoverageGeometry/iwxxm:ElevatedPoint/iwxxm:elevation` | `iwxxm/ElevatedPoint/iwxxm:elevation` is a mandatory element and a nilReason is required to be included if it is not provided |
| (9) Local Name for the Observation or Sensor | Name of local sensor (i.e. RWY 27L TDZ and for any additional sensor sites e.g. well-known location name) | O | `iwxxm:targetCoverage/iwxxm:targetCoverageCommonName` |  |
| (10) Runway Identifier– when necessary | Identifier of the runway (e.g. RWY 27L and RWY 08R; for e.g. wind, visibility, RVR whenever sensors located along the runway) | M | `iwxxm:applicableAeronauticalFeature/aixm:RunwayDirection/aixm:designator` |  |
| (11) Runway Section – when necessary | Runway section (TDZ, MID, END, e.g. for wind, visibility, RVR whenever sensors located along the runway) | M | `iwxxm:applicableAeronauticalFeature/aixm:RunwayDirection/aixm:RunwayCentrelinePoint/aixm:role` | Code include START, ..., TDZ, MID, END, ... |
| (12) Observation Date and Time | Date (day, month, and year) and time (hour, minute, and second in UTC) of the observed meteorological information | M | `iwxxm:phenomenonTime/gml:TimeInstant` |  |
| (13) Information Source | Description on whether the element is observed manually (MANUAL) when there is human intervention; or automatically (AUTO), if the value is directly from a sensor, through AWOS system or other observation system without human intervention. | M |  | (To be included) |
| (14) Observation update rate (Note 1) | Time period (in minutes, hours, or seconds) until the next value is observed | M |  | (To be included) |

* Note 1: From the IRD _the minimum update rate is 1 hour (or 30 minutes, based on current national METAR reporting practise), but other update rates are allowed as optional. The expected update rate of each parameter is to be included in the metadata and the SWIM Service Overview.  If the update rate is less than 30 minutes, some elements and requirements are not required. This is stated in each of the parameter descriptions.  To allow flexibility and provide consistency with current practises, any other update criteria based on local aerodrome operating minima, as agreed between the MET Service Provider and operators concerned, may be included in the AMOIS update criteria_.

## AMFIS
Each full AMFIS dataset will include the following standard metadata (The first 3 columns are copied from the document):
| Metadata | Description | (M)andatory / (O)ptional | Key | Remark |
| :- | :- | :-: | :- | :- |
| (a) Data Originator | Name of the authoritative source of information (the provider of the data) | M | `iwxxm:originatingCentre` |  |
| (b) Aerodrome Identifier | Aerodrome identifier ICAO code (published in ICAO Doc 7910) | M | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:locationIndicatorICAO` |  |
| (c) Aerodrome Location | Official reference point of aerodrome in coordinates, ARP (REF. AIP AD 2.2.1) | M | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:ARP/aixm:ElevatedPoint` |  |
| (d) Aerodrome Altitude | Official elevation of aerodrome in metres or feet (REF. AIP AD 2.2.3) | M | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:fieldElevation`<br>and<br>`iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:verticalDatum` |  |
| (e) Full Official Aerodrome Name | Full official plain text name of aerodrome (published in ICAO Doc 7910) | O | `iwxxm:referenceLocation/aixm:AirportHeliport/../name` |  |
| (f) Runway Identifier | Identifier of the aerodrome runway | O | `iwxxm:targetCoverage/aixm:RunwayDirection/aixm:designator` | Choice of a mandatory item? |
| (g) Runway Section | Identifier of runway section (TDZ, MID, END) | O | `iwxxm:targetCoverage/aixm:RunwayDirection/aixm:RunwayCentrelinePoint/aixm:role` | Code include START, ..., TDZ, MID, END, ...<br>Choice of a mandatory item? |
| (h) Forecast Date and Time | Date (day, month, and year) and time (hour, minute, second in UTC) of publication of the information / data set | M | `iwxxm:issueTime/gml:TimeInstant` |  |
| (i) Validity Date / Time | The period of validity of the content (valid until new value for the time step is published or the time step of the value has passed) | M |  | (To be included) |
| (j) Forecast Horizon | The time period of the last forecast time step available at the issue time (e.g. 24h, 30h) | M |  | (To be included) |
| (k) Forecast Update Rate | The maximum time period until the next forecast data set will be available | M |  | (To be included) |
| (l) Forecast Time Step | The time period between each parameter (e.g. 30 minutes for 3-hour forecasts, or 60 minutes for forecasts longer than 3 hours) | M |  | (To be included) |
| (m) Horizontal Extent of Elements | The representativeness /minimum horizontal extent of the forecasted meteorological element | M |  | Covered in `iwxxm:targetCoverage`? |

For each parameter being forecasted and made available outside of the full AMFIS dataset, the following information will be provided as metadata:
| Metadata | Description | (M)andatory / (O)ptional | Key | Remark |
| :- | :- | :-: | :- | :- |
| (n) Validity Date / Time | The period of validity of the content (valid until new value for the time step is published or the time step of the value has passed) | M |  | Redundant? |
| (o) Runway Identifier | Identifier of the aerodrome runway | O |  | Redundant? |
| (p) Runway Section | Identifier of runway section (TDZ, MID, END) | O |  | Redundant? |
| (q) Ceiling threshold | If not adhering to the ICAO Annex 2 definition of ceiling, local threshold is defined | O |  | (To be included) |