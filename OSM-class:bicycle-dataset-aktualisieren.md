## OSM Wiki
OSM und nützliche Infos zum RadlVorrang Netz München
* https://github.com/MunichWays/OSM/wiki/OSM-RadlVorrang-Netz-f%C3%BCr-M%C3%BCnchen

## Overpass Turbo Export
genutzt in https://t1p.de/Radnetzvergleich

* gehe zu http://overpass-turbo.eu/
* ausführlichere Beschreibungen im MunichWays OSM Wiki https://github.com/MunichWays/OSM/wiki/Overpass-turbo

### Abfrage ausführen

```python
[out:json][timeout:25];
// gather results
(
  // query part for: “"class:bicycle"=*”
  node["class:bicycle"]({{bbox}});
  way["class:bicycle"]({{bbox}});
  relation["class:bicycle"]({{bbox}});
);
// print results
out body;
>;
out skel qt;
```
* Auf die Frage "zuviele Daten" auf trotzdem ausführen klicken.

siehe weitere overpass turbo abfragen im OSM Wiki: https://github.com/MunichWays/OSM/wiki/Overpass-turbo

### Exportieren als GeoJSON
* aktuellste Anleitung siehe [Carto Datasets-Update-Anleitung osm](https://github.com/MunichWays/Carto/wiki/Datasets-Update-Anleitung#4-osm-classbicycle-exportieren)
* Karte: Menü Exportieren > Aktuelle Kartenansicht
* Die Datei "osm_class_bicycle_munich_V01.geojson" wird per ftp im munichways.de Webspace gespeichert und automatisch in Carto alle 24 Stunden syncronisiert

Das Ergebnis ist am nächsten Tag in der Carto-Karte OSM-Abgleich sichtbar in [https://t1p.de/Radnetzvergleich](https://t1p.de/Radnetzvergleich)

Alt nicht mehr nötig ab 04.08.2023

~~### geojson Datei in Carto importieren~~

~~* In Carto Dataset hochladen, Menü folgen Reiter "Data", Button "New Dataset", "From a new connection/file": geojson > lokal gespeicherte Datei~~ auswählen > "Connect Dataset"~~
~~* gehe zum Dataset _osm_class_bicycle_ und öffne das SQL-Fenster~~

~~Insert von dataset _osm_class_bicycle_YYYY-MM-DD_ nach _osm_class_bicycle_ für die Karte~~

~~```SQL~~
~~truncate table osm_class_bicycle~~
~~```~~

~~```SQL~~
insert into osm_class_bicycle (
  cartodb_id, the_geom, id, id_1, name, class_bicycle, smoothness, highway, surface, bicycle, segregated, lit, oneway, cycleway, bicycle_road, oneway_bicycle, width, width_bicycle, cycleway_width
  )
SELECT cartodb_id, the_geom, id, id_1, name, class_bicycle, smoothness, highway, surface, bicycle, segregated, lit, oneway, cycleway, bicycle_road, oneway_bicycle, width, width_bicycle, cycleway_width
FROM public.osm_class_bicycle_2023_04_10
;
~~```~~
~~* Datum _FROM public.osm_class_bicycle_2023_04_10_ auf die zuvor aktuell hochgeladene Datei einstellen und ausführen~~

~~### Karte Radnetzvergleich~~ 
~~* gehe zu Maps "Radnetzvergleich (Radnetzvergleich (OSM/REM/MunichWays)~~
~~* öffne Enbene "OSM (class_bicycle)"~~
~~* gehe zu "Legend"~~
~~* ändere im Titel den aktuellen Stand, Beispiel: "Stand 12.06.2023"~~
~~* klicke "Publish" > "Update"~~