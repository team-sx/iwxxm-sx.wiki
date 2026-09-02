## Details
2026-Sep-02, 12:00-13:00 UTC, Webex

## Agenda
1. Review of the requirements in Internal Reference Document - AMOIS and AMFIS v1.0
1. Technical issues to be resolved:
   1. `iwxxm:PhenomenonGeometry` in WxObject adequately describes the boundary of a phenomenon, but it is not supposed to be used to describe a region of interest
   1. In OMS ([see Ilkka's excellent summary](https://github.com/team-sx/iwxxm-sx/wiki/Alignment-of-AMOIS-AMFIS-data-model-to-ISO-19156:2023-Observations,-measurements-and-samples-(OMS)-standard-concepts)) an observation can be attributed to a "product" (e.g. an anemometer next to the runway infers wind condition at TDZ over the runway).  In real life use only the wind condition at TDZ is important to end users; it is the producer's responsibility to choose the best data source. 
1. How to make contributions (schemas, sample instances, etc.)

## Notes (To be discussed at the meeting)
1. Review of the requirements:
   * Need ordered descriptions of reference locations/coverages (e.g. Aerodrome -> RWY -> TDZ, Aerodrome -> significant point, etc.)
   * Need to resolve overlapping reference locations/coverages for wind at an aerodrome (coming from METAR) and wind at TDZ of a RWY at an aerodrome (coming from LRR).  Are the descriptions of reference locations/coverages good enough for filtering (need API examples for confirmation).
   * Need to confirm if descriptions of reference locations/coverages are generic proxies to sensor location and measuring volume, the former are expected to be used by default while the latter by advanced users.
1. The need of a new element in place of `iwxxm:PhenomenonGeometry` to describe a region of interest:
   * The original intention of iwxxm:PhenomenonGeometry is to describe the spatial coverage occupied by the phenomenon being mentioned in a WxObject.  This works well in SIGWX and VA.
   * But when we are talking about an observation or measurement we are usually referring to the sampling space instead of the spatial bound of the phenomenon.  This is further complicated when the observation or measurement within the sampling space is being used to infer the conditions in a larger space (e.g. an aerodrome represented by a coverage within 8km from the ARP).
   * The following is once again the humble WxObject:
      ```
      <iwxxm:MeteorologicalFeature>
         <gml:identifier ... />
         <iwxxm:phenomenonCategory />
         <iwxxm:phenomenonTime />
         <iwxxm:phenomenon />
         <iwxxm:phenomenonGeometry />
         <iwxxm:phenomenonProperty />
      </iwxxm:MeteorologicalFeature>
      ```
   * As suggested by Ilkka, a new "Region of Interest" element could be used to describe the sensor sampling space or the representative space it inferred:
      ```
      <iwxxm:MeteorologicalFeature>
         <gml:identifier ... />
         <iwxxm:phenomenonCategory />
         <iwxxm:phenomenonTime />
         <iwxxm:phenomenon />
         <iwxxm:phenomenonRegionOfInterest />
         <iwxxm:phenomenonProperty />
      </iwxxm:MeteorologicalFeature>
      ```
1. Examples taking the above into account (conceptual, not actual representation).  The regions of interest are shown referenced by common/well-known names but optional geographical reference could (or 'should' in the case of winds aloft a waypoint?) be included:
   * Wind at aerodrome VHHH
      ```
      <iwxxm:MeteorologicalFeature>
         <iwxxm:phenomenon>Wind</iwxxm:phenomenon>
         <iwxxm:phenomenonRegionOfInterest>
            <iwxxm:phenomenonROICommonName>Aerodrome-VHHH</iwxxm:phenomenonROICommonName>
            <iwxxm:phenomenonROIGeometry>8km from ARP</iwxxm:phenomenonROIGeometry>   <-- Geometry of ROI (Conditional)
         </iwxxm:phenomenonRegionOfInterest>
         <iwxxm:phenomenonProperty />   <-- Actual observation data goes in here
      </iwxxm:MeteorologicalFeature>
      ```
   * Wind at TDZ of RWY25RA of aerodrome VHHH
      ```
      <iwxxm:MeteorologicalFeature>
         <iwxxm:phenomenon>Wind</iwxxm:phenomenon>
         <iwxxm:phenomenonRegionOfInterest>
            <iwxxm:phenomenonROICommonName>Aerodrome-VHHH/RWY25RA/TDZ</iwxxm:phenomenonROICommonName>
         </iwxxm:phenomenonRegionOfInterest>
         <iwxxm:phenomenonProperty />   <-- Actual observation data goes in here
      </iwxxm:MeteorologicalFeature>
      ```
   * Wind at waypoint SIERA of aerodrome VHHH TMA (waypoints of upper air routes should belong to FIR instead?)
      ```
      <iwxxm:MeteorologicalFeature>
         <iwxxm:phenomenon>Wind</iwxxm:phenomenon>
         <iwxxm:phenomenonRegionOfInterest>
            <iwxxm:phenomenonROICommonName>Aerodrome-VHHK/TMA-SIERA</iwxxm:phenomenonROICommonName>
            <iwxxm:phenomenonROIGeometry>Point xxN xxxE</iwxxm:phenomenonROIGeometry>   <-- Geometry of ROI (Conditional)
         </iwxxm:phenomenonRegionOfInterest>
         <iwxxm:phenomenonProperty />   <-- Actual observation data goes in here
      </iwxxm:MeteorologicalFeature>
      ```
   * Wind at aerodrome VHHH inferred by sensor data
      ```
      <iwxxm:MeteorologicalFeature>
         <iwxxm:phenomenon>Wind</iwxxm:phenomenon>
         <iwxxm:phenomenonRegionOfInterest>
            <iwxxm:phenomenonROICommonName>Aerodrome-VHHH</iwxxm:phenomenonROICommonName>
         </iwxxm:phenomenonRegionOfInterest>
         <iwxxm:phenomenonProperty>
            ...   <-- Actual observation data goes in here
            <iwxxm:dataSource>Sensor1234/8a8deb37-2244-45fd-a6f9-8f79333de620</iwxxm:dataSource>
      </iwxxm:MeteorologicalFeature>

      - or -

      <iwxxm:MeteorologicalFeature>
         <iwxxm:phenomenon>Wind</iwxxm:phenomenon>
         <iwxxm:phenomenonRegionOfInterest>
            <iwxxm:phenomenonROICommonName>Aerodrome-VHHH</iwxxm:phenomenonROICommonName>
         </iwxxm:phenomenonRegionOfInterest>
         <iwxxm:phenomenonProperty>
            <iwxxm:MeteorologicalFeature>
               <gml:identifier ...>8a8deb37-2244-45fd-a6f9-8f79333de620</gml:identifier>
               <iwxxm:phenomenon>Wind</iwxxm:phenomenon>
               <iwxxm:phenomenonRegionOfInterest>Aerodrome-VHHH/Sensor-S1234</iwxxm:phenomenonRegionOfInterest>
               <iwxxm:phenomenonProperty />   <-- Actual observation data goes in here
            </iwxxm:MeteorologicalFeature>
         <iwxxm:phenomenonProperty>
      </iwxxm:MeteorologicalFeature>

      - or if the sensor WxObject is an online resource identified by UUID 8a8deb37-2244-45fd-a6f9-8f79333de620 -

      <iwxxm:MeteorologicalFeature>
         <iwxxm:phenomenon>Wind</iwxxm:phenomenon>
         <iwxxm:phenomenonRegionOfInterest>
            <iwxxm:phenomenonROICommonName>Aerodrome-VHHH</iwxxm:phenomenonROICommonName>
         </iwxxm:phenomenonRegionOfInterest>
         <iwxxm:phenomenonProperty xlink:href="http://online-resource-of-features?object-reference=8a8deb37-2244-45fd-a6f9-8f79333de620" />
      </iwxxm:MeteorologicalFeature>
      ```
1. Checking against the requirements in IRD v1.1 (Note that the use of words "mandatory" and "optional" is unclear.  Better options like "mandatory for all occasions" (e.g. issue time), "mandatory for specific occasions" (e.g. location) and "supplementary" (e.g. Full name of an aerodrome)):
<img src="https://github.com/user-attachments/assets/2363a513-6714-491d-91cf-e61e46210da7" />
<img src="https://github.com/user-attachments/assets/1e760b61-0f7c-46c9-8c5c-f46e73060792" />

5. Other things worth considering:
<img src="https://github.com/user-attachments/assets/3eebca81-eef7-4715-bbef-e994bddd6e78" />
<img src="https://github.com/user-attachments/assets/ccf8a962-d32d-46a4-8cc6-aaa2ad63a9cb" />

6. Contributing to this GitHub repository
   * Participants are welcomed to contribute to this GitHub repository with their views in particular on [sample instances](https://github.com/team-sx/iwxxm-sx/tree/main/IWXXM/examples) so that they can be used to confirm correctness of generated schemas and schematron rules.
   * TT-AvData has set up rules and workflows for contribution on its GitHub repositories.  They are borrowed for use on this GitHub repository and are summarised [here](https://github.com/team-sx/iwxxm-sx/wiki/Notes-to-Contributors).

## Decision and Action
1. Use of `iwxxm:phenomenonRegionOfInterest` to indicate an enclosed space (a) for an observation (sensor or human), (b) in which the meteorological condition within is inferred by an observation, and (c) for a forecast.
1. The structure of common name used and it support for information service operations like filtering

## Next Meeting
16 Sep 2026 12:00-13:00UTC

## Attendees from TT-AvData, WG-MIE and WG-MRAD
* Dirk Zinkhan (DWD)
* Svenja Koos (DWD)
* Joonas Eklund (FMI)
* Anu Lång (FMI)
* Rauhala Mikko (FMI)
* Ilkka Rinne (FMI)
* Terhi Nikkanen (FMI)
* Ashwin Naidu (BoM)
* Patric Desgagnes (NAVCAN)
* Tom Helms (FAA)
* Michiko Ikeda (JMA)
* BL Choy (HKO)