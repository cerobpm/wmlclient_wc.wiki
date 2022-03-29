# WHOS-Plata broker new accessor: timeseries-API

A new REST API especially designed for timeseries data is now available. You can find the OpenAPI based documentation at: [https://whos.geodab.eu/gs-service/timeseries-api/whos.html](https://whos.geodab.eu/gs-service/timeseries-api/whos.html)

The API is compliant with GeoJSON and JSON encoding of Observations & Measurements (currently OM-JSON is an OGC Discussion Paper: OGC 15-100r1 standard)

Here are some example requests (as before, the token {YOUR/TOKEN/HERE} should be replaced by the one obtained from the [WHOS registration page](https://whos.geodab.eu/gs-service/whos/registration.html)).

## 1) Requests to obtain basic information about sites in a view and optionally in a bounding box (pagination is supported)


https://whos.geodab.eu/gs-service/services/essi/token/{YOUR/TOKEN/HERE}/view/whos-plata/timeseries-api/monitoring-points?offset=1&limit=10

https://whos.geodab.eu/gs-service/services/essi/token/{YOUR/TOKEN/HERE}/view/whos-plata/timeseries-api/monitoring-points?offset=1&limit=10&west=-54&east=11.77&south=-36&north=-33

## 2) Request to obtain detailed information about the time series made available from a specific station (including data availability temporal extent)


https://whos.geodab.eu/gs-service/services/essi/token/{YOUR/TOKEN/HERE}/view/whos-plata/timeseries-api/timeseries?monitoringPoint=453FEA105F91E90699DE347066F0F805B719642E

## 3) Request to obtain data values from a specific subset of a timeseries


https://whos.geodab.eu/gs-service/services/essi/token/{YOUR/TOKEN/HERE}/view/whos-plata/timeseries-api/timeseries?monitoringPoint=453FEA105F91E90699DE347066F0F805B719642E&observedProperty=5095304878AC98A51DC4C2B3B3CBBAEBEA4963DF&beginPosition=2022-01-13T09:00:00Z&endPosition=2022-03-13T09:00:00Z