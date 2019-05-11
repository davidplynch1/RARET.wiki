## Introduction
Some County uses ArcGIS GeoServers and integrate it into their GIS Portal, we can examine the resource endpoints (URL) called by their map UI to retrieve the underlying data.

### Snohomish County WA
Source: http://www.snoco.org/App4/SPW/PWApp/roads/emclosure/index.html

### King County ArcGIS Feature / Map Server Query 
Source: MyCommute UI: https://gismaps.kingcounty.gov/mycommute/

### Pierce County ArcGIS Feature Server Query 
Source: https://piercecowa.maps.arcgis.com/apps/webappviewer/index.html?id=4c54e7a75b64424786eb817e74efa170

#### Extracted Resource URL of Interest
Plain JSON
```
https://services2.arcgis.com/1UvBaQ5y1ubjUPmd/arcgis/rest/services/PCEOC_RoadOperations/FeatureServer/0/query?f=json&where=response_status <> 'Resolved/No Further Action Needed'&returnGeometry=true&spatialRel=esriSpatialRelIntersects&outFields=*&outSR=2927&resultOffset=0&resultRecordCount=8000
```
GeoJSON
```
https://services2.arcgis.com/1UvBaQ5y1ubjUPmd/arcgis/rest/services/PCEOC_RoadOperations/FeatureServer/0/query?f=pgeojson&where=response_status <> 'Resolved/No Further Action Needed'&returnGeometry=true&spatialRel=esriSpatialRelIntersects&outFields=*&outSR=2927&resultOffset=0&resultRecordCount=8000

```
