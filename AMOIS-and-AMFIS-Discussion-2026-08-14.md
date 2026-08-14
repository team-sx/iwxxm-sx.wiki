## Details
2026-Aug-14, 06:00-07:00 UTC, Webex

## Agenda (Draft)
1. Ilkka has kindly provided XML schema drafts and examples for AMOIS/AMFIS at https://github.com/spatineo/iwxxm-sx/tree/amf.
2. Choy has (lately) pushed the a cleaned up version of IWXXM 2025-2 to GitHub to serve as the new baseline of IWXXM-SX.
   * More work has to be done:
      * The Common package has types not relevant to IWXXM-SX and will be removed in due course.  Shall we move those SX only types to a new package to have a cleaner separation with legacy stuff?
      * We may want to start testing the use of separate namespaces for packages (3 packages are already implemented with iwxxm:MeteorologicalFeature type, viz WAFS SIGWX FC, VONA and QVACI).
      * How do we deal with external packages which we only want parts of a feature type?
   * Resolving issues mentioned in previous meeting:
      * If iwxxm:PhenomenonGeometry describes "product" coverage and iwxxm:PhenomenonProperty describes "product" characteristics, what OM&S concepts can we bring in?
      * How can we put the optional real and being inferred observation under iwxxm:PhenomenonProperty?  Are we using full OM&S concepts here?  Do we need a new element at the same level as iwxxm:PhenomenonGeometry to contain such information?

## Notes

## Actions

## Next Meeting

## Attendees
* BL Choy
* Ilkka Rinne