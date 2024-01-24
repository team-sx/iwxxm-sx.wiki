## Details
2024-Jan-23, 14:45-15:45 UTC, Webex

## Agenda
1. Collaboration on developing aerodrome MET observation and forecast information services.
    * Time frame of FMI's own project
    * How can the development of IWXXM schemas fit into FMI's work plan
    * How can the development work align with the respective activities under WG-MRAD and WG-MIE.

## Notes (Draft)
1. Regarding expectation of the outcome:
2. Regarding IWXXM WxObject:
    * Basically a 4D bounding box characterized by properties
    * The properties normally include a MET parameter and associated metadata.  If the WxObject intends to represent a phenomenon, it can involve more than one MET parameter and associated metadata
    * There isn't any constraint on the representation of a MET parameter and its metadata, which can be scalar, vector, matrix, sequence, time series, etc.  While we may want to use predefined complex types (see [discussion](https://github.com/wmo-im/iwxxm/wiki/TT-AvData-Teleconference-2023-Aug-17#post-meeting-notes)) for properties, we may want to be careful not to overwhelm the simplicity and flexibility of WxObject with sophisticated complex types. As a matter of fact, WxObject is practically a simplified form of OGC O&M which is an overkill in representing parameters like pressure.
3. Regarding MET parameter representation:
    * A sequence of primitive data Vs consolidated data
        * 120 1-second wind data Vs a 2-minute mean wind - No known use case on user consolidation of primitive data
        * (TBC)

## Actions


## Next Meeting


## Attendees
* BL Choy
* Dirk Zinkhan
* Joonas Eklund
* (FMI consultant)