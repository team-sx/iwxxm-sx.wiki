## This document
Updated on 11 Nov 2026

## Source
Internal Reference Document - AMOIS and AMFIS (Version 1.1.  Updated on 28 Aug 2026)

## Details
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