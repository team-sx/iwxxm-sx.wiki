## Details
2026-Jun-29, 06:30-08:30 UTC, Webex

## Agenda (Draft)
1. Outcomes of ICAO METP WG-MIE/14 and WG-MRAD/6 in 2026
   1. WG-MIE/14:
      * Raised the need to create namespaces for individual IWXXM packages - Examples of initial thoughts:
         * Namespace: http://icao.int/iwxxm/amois/1.0
         * Namespace abbreviation: amois
         * Schema location: http://schemas.wmo.int/iwxxm/amois/1.0.0/amois.xsd
      * Raised the need for iwxxm:MeteorologicalFeature and iwxxm:MeteorologicalFeatureCollect (as well as its extensions) to carry more metadata
         * Structural metadata:
           * nilReason="http://codes.wmo.int/iwxxm/nil/inapplicable"
         * Operational/administrative metadata:
           * reportStatus="NORMAL" permissibleUsage="OPERATIONAL“
           * Correction and backward reference (c.f. CCx)
           * To facilitate operations of the transport (e.g. AMQP)
   2. WG-MRAD/6:
      * Went deeper into the concept of dataset with individual iwxxm:MeteorologicalFeature (WxObject) as members of the set instead of a collection of them (c.f. legacy IWXXM METAR which is a collection of phenomena)
      * In AMOIS for a measured parameter (e.g. wind) it is still not clear what should coverage in a WxObject refer to (the sampling point/area/volume of the measurement or the point/area/volume it infers - this is because we seldom have sensors located exactly at the place we want to measure like runway centre line)
      * Further needs for metadata:
         * Descriptive metadata:
            * the kind of specifications the information is conforming to (e.g. averaging period of wind)
            * the conditional parameters that should come together under certain conditions (e.g. surface cross-/head-wind)
            * whether predefined in PANS-MET or locally agreed arrangements are being applied and what they are (e.g. a higher frequency time step, surface wind gust exceeding locally agreed thresholds)
2. A need to review iwxxm:MeteorologicalFeature taking into account of the above needs and the latest O, M and S, including how external schemas are being incorporated into IWXXM (import or no import)

## Notes

## Actions

## Next Meeting

## Attendees
* BL Choy
* Dirk Zinkhan
* Joonas Eklund
* Ilkka Rinne