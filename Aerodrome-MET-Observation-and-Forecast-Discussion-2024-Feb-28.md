## Details
2024-Feb-28, 14:00-14:00 UTC, Webex

## Agenda
1. Action items of last discussion
    * [ ] Ilkka will see if TSML has primitive types that can be used to describe time-value pairs in iwxxm:PhenomenonProperty
    * [ ] Choy will find out if there is any information model on probabilistic information
    * [ ] All are invited to share existing and potential use cases on consumption of MET information, including those in other aviation domains like air traffic control, search and rescue operations, etc., as well as challenges on creating mock ups, on GitHub Discussion
2. IWXXM-SXRC2 has been made available that includes changes in IWXXM 2025-2RC1
3. (Choy's proposal) OCG's views with regard to the physical implementation of their information models

## Notes
* Regarding TSML:
* Regarding probabilistic information:
    * [ECMWF](https://confluence.ecmwf.int/display/FUG/Section+8.1.9.1+Cumulative+Distribution+Function%2C+Probability+Density+Function) and [NCEP](https://www.wpc.ncep.noaa.gov/pwpf/about_pwpf_products.shtml) have descriptions on their probabilistic products
    * Apart from (i) probabilities of exceeding a threshold and (ii) percentile accumulations, one can also provide (iii) CDF/PDF to allow the consumer to do their own calculation (see example below)
    <p align="center"><img src="https://github.com/team-sx/iwxxm-sx/assets/30064374/4e776648-b23b-4fd3-b696-52bc1ddf04b8" width="75%"></p>

    * For (i) and (ii), we may want to have a standard set of thresholds and percentiles for use.  Producer provision of these values should also be allowed.  For (iii) one may provide [the first 3 moments](https://en.wikipedia.org/wiki/Moment_(mathematics)) of the distribution, or data points describing the CDF/PDF
    * Additional CDF/PDF on climatology and/or model climatology may be able to provide extra information conducive to conclusions like confidence of prediction or occurrence of extreme?
    * Available standards:
        * Checking [WMO No.306 Vol. I.2](https://library.wmo.int/records/item/35625-manual-on-codes-volume-i-2-international-codes?offset=1) there are (GRIB) templates and (BUFR) sequences on provision of probability and percentile data but not the associated CDF/PDF
        * The [OGC Uncertainty Markup Language (UncertML)](https://portal.ogc.org/files/?artifact_id=33234&usg=AOvVaw1mvNBCRZgYnvGFHH3MEdP6&opi=89978449) is a conceptual model and it has representations on probability distributions (**Caution: Don't visit the website www&#46;uncertml&#46;org mentioned in the document as it is no longer showing information on Uncertainty Markup Language**):
        <p align="center"><img src="https://github.com/team-sx/iwxxm-sx/assets/30064374/166d7405-8ac3-4faa-b1a4-6c7935cd813c" width="50%"></p>

        * The [OGC NetCDF Uncertainty Conventions (NetCDF-U)](https://portal.ogc.org/files/?artifact_id=46702&usg=AOvVaw1j6IEv7eQR36PxCHuWY615&opi=89978449) is based on UncertML and has provisions to encode distributions:
        <p align="center"><img src="https://github.com/team-sx/iwxxm-sx/assets/30064374/a7084e87-576e-41c0-b89d-2ba8918c2a01" width="50%"></p>

* Regarding use cases:

## Actions


## Next Meeting
* Discussion topics (Tentative):
    1. Do we want to pull together WxObjects (i.e. iwxxm:MeteorologicalFeature), and may be addition information, to create an iwxxm:MeteorologicalFeatureCollection to tell a story (c.f. TAF) and what they are
    2. Whether we allow distribution of WxObjects without the use of iwxxm:MeteorologicalFeatureCollection in certain information services (Explanation: In the WMO Workshop on Standardization of First-mile Data Collection from Automatic Observing Stations and Platforms held from 19 to 21 Feb 2024, the Chair of HMEI had expressed his views on the first mile of future sensors (see Slide 16 of [his presentation](https://github.com/team-sx/iwxxm-sx/files/14387543/HMEI.Perspective.-.HMEI.pdf)).  In fact, recent popularity of IoT has convinced people that it is possible for a field sensor to provide well formatted and quality controlled data suitable for use by consumers without the need of centralized processing.  So in future, the aerodrome MET observation information service can provide a collection of various WxObjects as a snapshot of the weather situation at that time (c.f. METAR/SPECI), or in the form of a datastream of WxObjects of individual MET parameter (c.f. display of runway information in control tower).  In a similar way, some users may, for example, only want to get updates to the forecast temperature for takeoff preparation so a single datastream of temperature forecast may be enough)
    3. We may need to identify typical use cases to substantiate decisions regarding the above

## Attendees
* BL Choy
* Dirk Zinkhan
* Joonas Eklund
* Ilkka Rinne
* Kuscherka Jens