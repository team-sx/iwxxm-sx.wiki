## Details
2024-Feb-28, 14:00-14:00 UTC, Webex

## Agenda
1. Action items of last discussion
    * [ ] Ilkka will see if TSML has primitive types that can be used to describe time-value pairs in iwxxm:PhenomenonProperty
    * [ ] Choy will find out if there is any information model on probabilistic information
    * [ ] All are invited to share existing and potential use cases on consumption of MET information, including those in other aviation domains like air traffic control, search and rescue operations, etc., as well as challenges on creating mock ups, on GitHub Discussion
2. IWXXM-SXRC2 has been made available that includes changes in IWXXM 2025-2RC1
3. (Subject to confirmation) OCG's views with regard to the physical implementation of their information models

## Notes
* Regarding TSML:
* Regarding probabilistic information:
    * [ECMWF](https://confluence.ecmwf.int/display/FUG/Section+8.1.9.1+Cumulative+Distribution+Function%2C+Probability+Density+Function) and [NCEP](https://www.wpc.ncep.noaa.gov/pwpf/about_pwpf_products.shtml) have descriptions on their probabilistic products
    * Apart from (i) probabilities of exceeding a threshold and (ii) percentile accumulations, one can also provide (iii) CDF/PDF to allow the consumer to do their own calculation (see example below)
    <p align="center"><img src="https://github.com/team-sx/iwxxm-sx/assets/30064374/4e776648-b23b-4fd3-b696-52bc1ddf04b8" width="75%"></p>

    * For (i) and (ii), we may want to have a standard set of thresholds and percentiles for use.  Producer provision of these values should also be allowed.  For (iii) one may provide [the first 3 moments](https://en.wikipedia.org/wiki/Moment_(mathematics)) of the distribution, or data points describing the CDF/PDF
    * Additional CDF/PDF on climatology and/or model climatology may be able to provide extra information conducive to conclusions like confidence of prediction or occurrence of extreme?
    * Checking [WMO No.306 Vol. I.2](https://library.wmo.int/records/item/35625-manual-on-codes-volume-i-2-international-codes?offset=1) there are (GRIB) templates and (BUFR) sequences on provision of probability and percentile data but not the associated CDF/PDF
* Regarding use cases:

## Actions


## Next Meeting


## Attendees
* BL Choy
* Dirk Zinkhan
* Joonas Eklund
* Ilkka Rinne
* Kuscherka Jens