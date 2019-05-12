## Introduction
Some County uses ArcGIS GeoServers and integrate it into their GIS Portal, we can examine the resource endpoints (URL) called by their map UI to retrieve the underlying data.

The county UIs typically call a ArcGIS geoserver or featureserver to retrieve data from the underlying geodatabases.

An example of a Google Maps based UI displaying geodata from the county geoserver APIs can be found at: http://sscchan.github.io/indexClosure.html . The sourcecode of the pages includes King, Pierce, Renton, Redmond and Sammamish county data.

## County Road Closure Map UIs

### Snohomish County WA
Source: http://www.snoco.org/App4/SPW/PWApp/roads/emclosure/index.html

### King County ArcGIS Feature / Map Server Query 
Source: MyCommute UI: https://gismaps.kingcounty.gov/mycommute/

### Pierce County ArcGIS Feature Server Query 
Source: https://piercecowa.maps.arcgis.com/apps/webappviewer/index.html?id=4c54e7a75b64424786eb817e74efa170

## Extracting geodata resource endpoints:
1. Navigate to the county's MapUI
2. Open the browser's developer tools, navigate to the network / call dashboard.
3. Reload to capture all calls to resource endpoints.
4. Examine call headers to locate relevant endpoints, typically they involve keywords like "arcgis", "mapserver", "qury" in the URL.
5. Truncate the URL to FeatureServer or Geoserver levels to reach the geoserver REST directory, eg. `https://services2.arcgis.com/1UvBaQ5y1ubjUPmd/arcgis/rest/services/PCEOC_RoadOperations/FeatureServer/`
6. Use the geoserver directory to discover how to construct the URL with data of interest. Pay particular attention to which output format the geoserver API can return: geojson, kmz, json, etc.

Example Extracted Resource URL of Interest
Plain JSON
```
https://services2.arcgis.com/1UvBaQ5y1ubjUPmd/arcgis/rest/services/PCEOC_RoadOperations/FeatureServer/0/query?f=json&where=response_status <> 'Resolved/No Further Action Needed'&returnGeometry=true&spatialRel=esriSpatialRelIntersects&outFields=*&outSR=2927&resultOffset=0&resultRecordCount=8000
```
GeoJSON
```
https://services2.arcgis.com/1UvBaQ5y1ubjUPmd/arcgis/rest/services/PCEOC_RoadOperations/FeatureServer/0/query?f=pgeojson&where=response_status <> 'Resolved/No Further Action Needed'&returnGeometry=true&spatialRel=esriSpatialRelIntersects&outFields=*&outSR=2927&resultOffset=0&resultRecordCount=8000
```
