# Profile of TSML 1.3 XML Schemas

The proposed IWXXM profile of the OGC TimeseriesML 1.3 Standard XML Schemas only includes a subset of the TSML 1.3 elements and types. It also noes not import the O&M 2.0 schemas like the official TSML 1.3 schema does.

The retained TSML 1.3 schema sections include:
* timeseriesTVP.xsd
* timeseriesMetadata.xsd (O&M import removed)

The following sections are NOT included:
* timeseriesDR.xsd
* observationProcess.xsd
* monitoringFeature.xsd
* collection.xsd

## Modifications on the TSML schema files
### timeseriesTVP.xsd
* TimeseriesTVP/defaultPointMetadata/PointMetadata multiplicity [Line 101](https://github.com/team-sx/iwxxm-sx/blob/6f485d4e7293a5ff8831024f47dc4afe3ec5bf94/externalSchema/schemas.opengis.net/tsml-iwxxm/1.3/timeseriesTVP.xsd#L101): Laxed multiplicity from ```1``` to ```1..n``` to allow for separate default point metadata for each of the record fields
* TimeValuePair/metadata/PointMetadata multiplicity [Line 138](https://github.com/team-sx/iwxxm-sx/blob/6f485d4e7293a5ff8831024f47dc4afe3ec5bf94/externalSchema/schemas.opengis.net/tsml-iwxxm/1.3/timeseriesTVP.xsd#L139): Laxed multiplicity from ```1``` to ```1..n``` to allow for separate default point metadata for each of the record fields

### timeseriesMetadata.xsd
* Removed import on O&M Schemas [Line 22](https://github.com/team-sx/iwxxm-sx/blob/6f485d4e7293a5ff8831024f47dc4afe3ec5bf94/externalSchema/schemas.opengis.net/tsml-iwxxm/1.3/timeseriesMetadata.xsd#L22)
* Changed ```PointMetadata/relatedObservation``` from om:OM_ObservationPropertyType to gml:FeaturePropertyType [Line 95](https://github.com/team-sx/iwxxm-sx/blob/6f485d4e7293a5ff8831024f47dc4afe3ec5bf94/externalSchema/schemas.opengis.net/tsml-iwxxm/1.3/timeseriesMetadata.xsd#L95)
* Changed ```PointMetadata/qualifier``` from swe:QuantityPropertyType to swe:AbstractSimpleComponentPropertyType to accomodate QuantityRanges [Line 106](https://github.com/team-sx/iwxxm-sx/blob/6f485d4e7293a5ff8831024f47dc4afe3ec5bf94/externalSchema/schemas.opengis.net/tsml-iwxxm/1.3/timeseriesMetadata.xsd#L106)
* Changed the type of ```TimeseriesMetadata/parameter``` from om:NamedValuePropertyType to tsml:NamedValuePropertyType [Line 204](https://github.com/team-sx/iwxxm-sx/blob/6f485d4e7293a5ff8831024f47dc4afe3ec5bf94/externalSchema/schemas.opengis.net/tsml-iwxxm/1.3/timeseriesMetadata.xsd#L204)
* Borrowed the NameValue from the O&M Schema to provide the content for the ```parameter``` [Line 221](https://github.com/team-sx/iwxxm-sx/blob/6f485d4e7293a5ff8831024f47dc4afe3ec5bf94/externalSchema/schemas.opengis.net/tsml-iwxxm/1.3/timeseriesMetadata.xsd#L221)

## Extensions of the TSML types and elements

These are currently in the ```iwxxm``` namespace, but some of them could be candidates for inclusion into the TSML 2.0 XML Schemas.

### FieldSpecificPointMetadata extends tsml:PointMetadata

### LinkedTimeseriesTVP extends tsml:TimeseriesTVP

### RecordTVP extends tsml:TimeValuePair

### RangeRecordTVP extends tsml:TimeValuePair

### DistributionRecordTVP extends tsml:TimeValuePair

## Extensions to SWE Common types and elements

TODO

