### Pierce County ArcGIS Feature Server Query for Road Condition Data
Plain JSON
```
https://services2.arcgis.com/1UvBaQ5y1ubjUPmd/arcgis/rest/services/PCEOC_RoadOperations/FeatureServer/0/query?f=json&where=response_status <> 'Resolved/No Further Action Needed'&returnGeometry=true&spatialRel=esriSpatialRelIntersects&outFields=*&outSR=2927&resultOffset=0&resultRecordCount=8000
```
GeoJSON
```
https://services2.arcgis.com/1UvBaQ5y1ubjUPmd/arcgis/rest/services/PCEOC_RoadOperations/FeatureServer/0/query?f=pgeojson&where=response_status <> 'Resolved/No Further Action Needed'&returnGeometry=true&spatialRel=esriSpatialRelIntersects&outFields=*&outSR=2927&resultOffset=0&resultRecordCount=8000

```
