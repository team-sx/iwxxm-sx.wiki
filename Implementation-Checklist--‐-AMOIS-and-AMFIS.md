## This document
Updated on 10 Nov 2026

## Source
Internal Reference Document - AMOIS and AMFIS (Version 1.1.  Updated on 28 Aug 2026)

## AMOIS
Each observation will include standard metadata as follows:
| Metadata | Description | (M)andatory / (O)ptional | Key | Remark |
| :- | :- | :-: | :- | :- |
| Data Originator | Name of the authoritative source of information (the provider of the data) | M | `iwxxm:originatingCentre` |  |
| Aerodrome Identifier | Aerodrome identifier ICAO code (published in ICAO Doc 7910) | M | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:locationIndicatorICAO` |  |
| Aerodrome Location | Official reference point of aerodrome in coordinates, ARP (REF. AIP AD 2.2.1) | M | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:ARP/aixm:ElevatedPoint` |  |
| Aerodrome Altitude | Official elevation of aerodrome in metres or feet (REF. AIP AD 2.2.3) | M | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:fieldElevation`<br>and<br>`iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:verticalDatum` |  |
| Full Official Aerodrome Name | Full official plain text name of aerodrome (published in ICAO Doc 7910) | O | `iwxxm:referenceLocation/aixm:AirportHeliport/../name` |  |
| Issue Date and Time | Date (day, month, and year) and time (hour, minute, second in UTC) of publication of the information / data set | M | `iwxxm:phenomenonTime/gml:TimeInstant` |  |

## AMFIS
Each full AMFIS dataset will include the following standard metadata:
| Metadata | Description | (M)andatory / (O)ptional | Key | Remark |
| :- | :- | :-: | :- | :- |
| Data Originator | Name of the authoritative source of information (the provider of the data) | M | `iwxxm:originatingCentre` |  |
| Aerodrome Identifier | Aerodrome identifier ICAO code (published in ICAO Doc 7910) | M | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:locationIndicatorICAO` |  |
| Aerodrome Location | Official reference point of aerodrome in coordinates, ARP (REF. AIP AD 2.2.1) | M | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:ARP/aixm:ElevatedPoint` |  |
| Aerodrome Altitude | Official elevation of aerodrome in metres or feet (REF. AIP AD 2.2.3) | M | `iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:fieldElevation`<br>and<br>`iwxxm:referenceLocation/aixm:AirportHeliport/../aixm:verticalDatum` |  |
| Full Official Aerodrome Name | Full official plain text name of aerodrome (published in ICAO Doc 7910) | O | `iwxxm:referenceLocation/aixm:AirportHeliport/../name` |  |
| Runway Identifier | Identifier of the aerodrome runway | O |  | Conditional? (i.e. Mandatory in certain reports) |
| Runway Section | Identifier of runway section (TDZ, MID, END) | O |  | Conditional? (i.e. Mandatory in certain reports) |
| Forecast Date and Time | Date (day, month, and year) and time (hour, minute, second in UTC) of publication of the information / data set | M | `iwxxm:phenomenonTime/gml:TimeInstant`<br>or<br>`iwxxm:phenomenonTime/gml:TimePeriod` | Need clarification on description whether gml:TimeInstant or gml:TimePeriod should be used |