# Standard OSM Karen
siehe https://wiki.openstreetmap.org/wiki/Raster_tile_providers 

# Eigenes Karten-Layout einbinden

## Mapbox Karten Layout

**Kurzanleitung**
- in Mapbox anmelden
- Karte auswählen
- auf **Share** oben rechts klicken
- Reiter **Third Party**
- QGis oder Carto auswählen
- URL kopieren und in Carto als Baselayer verwenden 

**Beispiele für Kartendruck:** 

## Carto
Anleitung zum einbinden:
https://docs.mapbox.com/help/tutorials/carto/

In Mapbox:
* click the  Share your style icon
* scroll down to the Developer resources tab
* Click the Third party option
* CARTO from the dropdown
* Copy the URL by clicking the  clipboard icon

In Carto
* back in CARTO, paste the Share URL you copied in the previous step into the text box, then click on ADD BASEMAP

URL zum Einbinden: https://api.mapbox.com/styles/v1/thomas-munichways/cknbksjaz0rgc17r1kpgjv8s4/tiles/256/{z}/{x}/{y}@2x?access_token=pk.eyJ1IjoidGhvbWFzLW11bmljaHdheXMiLCJhIjoiY2tuYmtiZnk4MHlpaTJ3bXVyc3ZtNXAxdSJ9.Vc0GH9oO2E2CXGQ1pbEc_A

## QGis
Unterschied zu Carto ist "/wmts?" in der Mitte der url

URL zum Einbinden: https://api.mapbox.com/styles/v1/thomas-munichways/cknbksjaz0rgc17r1kpgjv8s4/wmts?access_token=pk.eyJ1IjoidGhvbWFzLW11bmljaHdheXMiLCJhIjoiY2tuYmtiZnk4MHlpaTJ3bXVyc3ZtNXAxdSJ9.Vc0GH9oO2E2CXGQ1pbEc_A

Achtung: In öffenlichen Onlinekarten besteht die Gefahr, dass Gebühren von Mapbox erhoben werden, wenn bestimmte Obergerenzen von Aufrufen überschritten werden.