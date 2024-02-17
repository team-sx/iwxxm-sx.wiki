This page lists out thoughts regarding the design of IWXXM-SX.  There is no guarantee that these thoughts will be implemented in the information model.

* Regarding MET parameter representation:
    * There is no known use case on user consolidation of primitive data (e.g. The 120 1-second data used to calculate the 2-minute mean) (See [2024 Jan 23 discussion](https://github.com/team-sx/iwxxm-sx/wiki/Aerodrome-MET-Observation-and-Forecast-Discussion-2024-Jan-23))
    * Data points on a time series may have variable time intervals (See [2024 Jan 23 discussion](https://github.com/team-sx/iwxxm-sx/wiki/Aerodrome-MET-Observation-and-Forecast-Discussion-2024-Jan-23))

* Regarding information model design:
    * External schemas are likely to be self-contained; direct use may bring in redundant features.  Using their primitive features to build local features may better suit our use cases and maintain interoperability (See [2024 Jan 23 discussion](https://github.com/team-sx/iwxxm-sx/wiki/Aerodrome-MET-Observation-and-Forecast-Discussion-2024-Jan-23))