## Details
2026-Jun-29, 06:30-08:30 UTC, Webex

## Agenda (Draft)
1. Outcomes of ICAO METP WG-MIE/14 and WG-MRAD/6 in 2026
   1. WG-MIE/14:
      * Raised the need to create namespaces for individual IWXXM packages - Examples of initial thoughts:
         * Namespace: http://icao.int/iwxxm/amois/1.0
         * Namespace abbreviation: amois
         * Schema location: http://schemas.wmo.int/iwxxm/amois/1.0.0/amois.xsd
      * Raised the need for iwxxm:MeteorologicalFeature and iwxxm:MeteorologicalFeatureCollect (as well as its extensions) to carry metadata to facilitate operations of the transport (e.g. AMQP)
         * Structural metadata: 
<img width="806" height="66" alt="image" src="https://github.com/user-attachments/assets/a6f32dd7-d222-4dbc-9d29-dce3c7cffbb8" />

   2. WG-MRAD/6:
      * Went deeper into the concept of dataset with individual iwxxm:MeteorologicalFeature (WxObject) as members of the set instead of a collection of them (c.f. legacy IWXXM METAR which is a collection of phenomena)
      * In AMOIS for a measured parameter (e.g. wind) it is still not clear what should coverage in a WxObject refer to (the sampling point/area/volume of the measurement or the point/area/volume it infers - this is because we seldom have sensors located exactly at the place we want to measure like runway centre line)

## Notes

## Actions

## Next Meeting

## Attendees
* BL Choy
* Dirk Zinkhan
* Joonas Eklund
* Ilkka Rinne