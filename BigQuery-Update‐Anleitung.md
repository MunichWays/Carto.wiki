ab 2024 wechseln wir schrittweise vom alten Carto account (https://munichways.carto.com, user munichways) zum neuen Carto mit Google BigQuery Integration.
## Getting Started
* https://pinea.app.carto.com/
* User mail@munichways.de
* BigQuery: gehe im Hauptmenü links zu "Connections" (Projekt: carto-dw-ac-yq8go6t4)
* klicke auf den Button "Access console", verwende dazu deinen eigenen gmail Benutzer
* ein besserer Ansatz könnte sein anstatt BigQuery von Carto zu benutzen unser eigenes BigQuery zu verwenden:
* [BigQuery MunichWays](https://console.cloud.google.com/bigquery?project=munichways-409611&ws=!1m0)

Aktueller Arbeitsstand:

## Update Anleitung 
siehe https://github.com/MunichWays/Carto/wiki/Datasets-Update-Anleitung

noch zu übertragen, wenn ausgereift:
### Carto-Linien aktualisieren (optional)
* ggf. falls doch mal Änderungen der alten Carto-Linien gemacht werden: gehe zu Carto alt und exportiere alles aus dataset radlvorrangnetz als geojson und importiere im neuen Carto. 
### radlvorrangnetz_visualisieren aktualisieren
radlvorrangnetz_visualisieren wird mit den aktuellen Daten aus der Masterliste aktualisiert und in Maps verwendet. Das brauchen wir noch um die Radentscheid-Karten mit den Plandaten wie bisher anzuzeigen.
* gehe zu [BigQuery MunichWays](https://console.cloud.google.com/bigquery?project=munichways-409611&ws=!1m0)
```SQL
--> mehr Infos und Anleitungen im Wiki: https://github.com/MunichWays/Carto/wiki/BigQuery-Update%E2%80%90Anleitung
--> auch als geplante Abfrage möglich

-- 1. Update datasets radlvorrangnetz_visualisieren
truncate table `carto-dw-ac-yq8go6t4.shared.radlvorrangnetz_visualisieren`;
-- Alle Datensätze in radlvorrangnetz_visualisieren einfügen
insert into `carto-dw-ac-yq8go6t4.shared.radlvorrangnetz_visualisieren` ( 
  cartodb_id, geom, strassenansicht_klick_mich, name, strecke, ist_situation, happy_bike_level, soll_massnahmen, massnahmen_kategorie_link, massnahmen_kategorie, kategorie_id
  , beschreibung, munichways_id, status_umsetzung, bezirk_link, neuralgischer_punkt, links
  , mw_rv_strecke, rsv_strecke, viel_kfz, netztyp_id, status_id
  , Status_2019, Status_2020, Status_2021, Status_2022, Status_2023, Status_2024, Status_2025
  , restriktionen, restriktionen_bike_level, realisierung
  , Massnahmen_Blatt, Massnahmen_Index, prio_gesamt, status_netzplanung
  , lhm_routen, Netztyp_Plan, Netztyp_Plan_ID, Netztyp_Ziel, Netztyp_Ziel_ID, Strecken_Link
  ) 
select 
  rv.cartodb_id, rv.geom, rvm.strassenansicht_klick_mich, rvm.name, rvm.strecke, rvm.ist_situation, rvm.happy_bike_level, rvm.soll_massnahmen, rvm.massnahmen_kategorie_link, rvm.massnahmen_kategorie, rvm.kategorie_id
  , rvm.beschreibung, rvm.munichways_id, rvm.status_umsetzung, rvm.bezirk_link, rvm.neuralgischer_punkt, rvm.links
  , rvm.mw_rv_strecke, rvm.rsv_strecke, rvm.viel_kfz, rvm.netztyp_id, rvm.status_id
  , rvm.Status_2019, rvm.Status_2020, rvm.Status_2021, rvm.Status_2022, rvm.Status_2023, rvm.Status_2024, rvm.Status_2025
  , rvm.restriktionen, rvm.restriktionen_bike_level, rvm.realisierung
  , rvm.Massnahmen_Blatt, rvm.Massnahmen_Index, rvm.prio_gesamt, rvm.status_netzplanung
  , rvm.lhm_routen, rvm.Netztyp_Plan, rvm.Netztyp_Plan_ID, rvm.Netztyp_Ziel, rvm.Netztyp_Ziel_ID, rvm.Strecken_Link
FROM `carto-dw-ac-yq8go6t4.shared.radlvorrangnetz` rv, `carto-dw-ac-yq8go6t4.shared.Masterliste_GoogleDrive_Sync` rvm 
where rv.cartodb_id=rvm.cartodbid_in_liste
order by rv.cartodb_id desc
;
--> verwendet in den Carto Maps 
------------
```

## Alte und optionale Schritte:
```SQL
/* 1. Optionale Checks */
/* 1.1 Linie (the_geom) in Carto rv, aber nicht in Masterliste (rvm) (z.B. Zeile wurde in Masterliste versehentlich gelöscht oder überschrieben) */
select rv.cartodb_id, rv.name, rv.farbe from `carto-dw-ac-yq8go6t4.shared.radlvorrangnetz` rv 
where rv.cartodb_id not in (select cartodbid_in_liste  from `carto-dw-ac-yq8go6t4.shared.Masterliste_GoogleDrive_Sync` where cartodbid_in_liste >0)
order by rv.cartodb_id
;
--> erwartet: keine Datensätze gefunden. Sonst recherchieren ob es in der Masterliste ergänzt oder korregiert werden muss.

/* 1.3 id in Masterliste (rvm) aber nicht in Carto rv (z.B. Typo oder tatsächlich in Carto gelöscht */
select rvm.cartodbid_in_liste, rvm.name, rvm.farbe, rvm.MunichWays_ID from `carto-dw-ac-yq8go6t4.shared.Masterliste_GoogleDrive_Sync` rvm 
where rvm.cartodbid_in_liste not in (select cartodb_id  from `carto-dw-ac-yq8go6t4.shared.radlvorrangnetz`)
order by rvm.cartodbid_in_liste
;
--> erwartet: keine Datensätze gefunden. Sonst recherchieren ob es in der Masterliste gelöscht oder korregiert werden muss.

/* 1.4 Doppelte cartodbid_in_liste */
SELECT cartodbid_in_liste, COUNT(*)
FROM `carto-dw-ac-yq8go6t4.shared.Masterliste_GoogleDrive_Sync` rvm
GROUP BY cartodbid_in_liste
HAVING COUNT(*) > 1
ORDER BY COUNT(*)
;
--> erwartet: nur x Fälle mit null (10.2023 35 Fälle) aber keine cartodbid_in_liste als Ergebnis --> falls doch Behebung: mehrfache cartodbid_in_liste in der Masterliste löschen
```

### Export als CSV 
- lokal speichern
- geoJSON umwandeln, wie? 

### CSV in geoJSON umwandeln - manuell mit QGIS
- QGIS (version 3.34.2-Prizren):
- Strg+Umschlt+T = Menü "Layer" > "Layer hinzufügen" > "Getrennte Textdatei als Layer hinzufügen"
- lokale csv Datei auswählen, (falls nicht vorausgefüllt "Geometrie-KBS" auswählen) > Button unten "Hinzufügen"
- importierten Layer mit rechter Maustaste anklicken
- "Export" > "Objekt speichern als" wählen
- Format "GeoJSON" bzw. "GeoJSON - Umbruch getrennt" (.geojsonl) für BigQuery
- "Dateiname" samt Speicherort wählen
- "Geometrietyp" automatisch

- in QGIS ist Gdal enthalten, damit soll die Umwandlung per console gehen: 

`ogr2ogr -f "GeoJSON" output_file_name.geojson input_file_name.csv`

## Ergebnis
* die Webanwendung Masterliste macht alles
  * OSM-Daten + Link zu unseren Daten per MunichWays_ID
  * geoJSON erzeugen, siehe https://github.com/MunichWays/Carto/wiki/Datasets-Update-Anleitung
  * darin enthalten: **IST_RadlVorrangNetz_MunichWays_V20.geojson**, siehe https://github.com/MunichWays/masterliste/wiki/GeoJSON-Datei-erstellen

## Nächste Schritte:
* alle unsere **MunichWays Strecken** sind durch die Webapp Masterliste im neuen GeoJson vorhanden: **IST_RadlVorrangNetz_MunichWays_V20**. 
  * To do Reste in App Masterliste mappen
  * siehe https://github.com/MunichWays/masterliste/wiki
* alle unsere **MunichWays Bewertungen** sind in **OSM **eingepflegt. To do Reste in OSM mappen
  * siehe https://github.com/MunichWays/OSM/wiki/How-To-OSM-Erg%C3%A4nzen
  * OSM-Daten (OSM class:bicycle per overpass turbo Abfrage wird nicht mehr benötigt)

### Wir haben 3 Anwendungen:
* **Carto Maps**
  * nutzt IST_RadlVorrangNetz_MunichWays_V20 und weiterhin dataset "radlvorrangnetz_visualisieren"
  * Carto alt Dataset Tabelle "radlvorranetz" mit den geo Koordinaten (nicht umziehen, weil in Carto neu nicht als geoJson exportiert werden kann)
* **App MunichWays**
  * nutzt derzeit geoJSON Datei "radlvorrangnetz_app_V07.geojson" aus https://www.munichways.de/App/
  * wird schon mit OSM-Daten aus V20 angereichert
* **radwegplanung-muenchen.de**
  * nutzt derzeit "radlvorrangnetz_masterliste_V07.geojson" aus GoogleDrive Ordner "Downloads". 
  * --> Michael müsste auf V20 umsteigen für die Ist-Daten von MunichWays und OSM.
  * die Plandaten nicht mehr von MunichWays nehmen, sondern von der Stadt. 

### Ziel
* Alle Ist-Daten sind in **IST_RadlVorrangNetz_MunichWays_V20** enthalten und Plandaten werden in radwegplanung-muenchen gepflegt.
* automatisiert als geopJSON in Download und im Web / ftp Verzeichnis ablegen.
