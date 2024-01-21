ab 2024 wechseln wir schrittweise vom alten Carto account (https://munichways.carto.com, user munichways) zum neuen Carto mit Google BigQuery Integration.
* https://pinea.app.carto.com/
* User mail@munichways.de
* BigQuery: gehe im Hauptmenü links zu "Connections" (Projekt: carto-dw-ac-yq8go6t4)
* klicke auf den Button "Access console", verwende dazu deinen eigenen gmail Benutzer
* ein besserer Ansatz könnte sein anstatt BigQuery von Carto zu benutzen unser eigenes BigQuery zu verwenden:
* [BigQuery MunichWays](https://console.cloud.google.com/bigquery?project=munichways-409611&ws=!1m0) : To Do: Datasets umziehen und in den neuen Carto Maps umswitchen.

Aktueller Arbeitsstand:

### geplante Abfrage "Update_Tables"
Folgende SQL Abfragen und Updates sind in BigQuery als **geplante Abfrage "Update_Tables"** automatisiert:
* Stand 2024-01-20
```SQL
--> mehr Infos und Anleitungen im Wiki: https://github.com/MunichWays/Carto/wiki/BigQuery-Update%E2%80%90Anleitung
--> workaround Carto Strecken von Carto 2023 nach Carto neu 2024 über radlvorrangnetz_app_V07. Voraussetzung:
-- 0. radlvorrangnetz_app_V07 im neuen Carto importieren, bestehende Tabelle überschreiben

-- 2. Update datasets
-- 2a Update dataset radlvorrangnetz_visualisieren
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
FROM `carto-dw-ac-yq8go6t4.shared.radlvorrangnetz_app_V07` rv, `carto-dw-ac-yq8go6t4.shared.Masterliste_GoogleDrive_Sync` rvm 
where rv.cartodb_id=rvm.cartodbid_in_liste
order by rv.cartodb_id desc
;
--> verwendet in den Carto Maps 
------------
-- 2b Update dataset radlvorrangnetz_master
/* neuer Ansatz um im neuen Carto Workflow automatisiert exportieren zu können. Vielleicht ist das Workflow Tool in Carto nicht der richtige Ansatz, dann könnte doch direkt in BigQuery mit dem SQL unten in 3a exportiert werden. So oder so geht es wohl nur als JSON oder csv und dann müssten wir mit dem tool ogr2ogr in geoJSON umwandeln. */
truncate table `carto-dw-ac-yq8go6t4.shared.radlvorrangnetz_master`;

-- Alle Datensätze in radlvorrangnetz_master einfügen
insert into `carto-dw-ac-yq8go6t4.shared.radlvorrangnetz_master` ( 
cartodb_id, geom
-- Anzeigereihenfolge Standard
, name, strassenansicht_klick_mich, strecken_link, mw_rv_strecke, netztyp_plan, netztyp_ziel, ist_situation, happy_bike_level, soll_massnahmen, massnahmen_kategorie_link, beschreibung, munichways_id , status_umsetzung, bezirk_link, neuralgischer_punkt, links
-- Anzeige erweitert für Karten Plan/Forderungen/Status etc.
, viel_kfz 
, massnahmen_blatt, massnahmen_index, prio_gesamt
-- Filter
, netztyp_plan_id, netztyp_ziel_id, kategorie_id, status_id
-- sonstiges
, restriktionen, restriktionen_bike_level
, realisierung, status_2019, status_2020, status_2021, status_2022, status_2023, status_2024, status_2025
, status_netzplanung
, rsv_boolean, rsv_strecke, alternative
, bild, mapillary_link, mapillary_img_id , bezirk_region, bezirk_nummer, bezirk_name, strecke, massnahmen_kategorie
-- alt löschen (wenn nicht in App verwendet)
, netztyp, netztyp_id, plan_netztyp_id, farbe
, last_updated
  ) 
SELECT rv.cartodb_id, rv.geom
-- Anzeigereihenfolge Standard
, rvm.name, rvm.strassenansicht_klick_mich, rvm.strecken_link, rvm.mw_rv_strecke, rvm.netztyp_plan, rvm.netztyp_ziel, rvm.ist_situation, rvm.happy_bike_level, rvm.soll_massnahmen, rvm.massnahmen_kategorie_link, rvm.beschreibung, rvm.munichways_id , rvm.status_umsetzung, rvm.bezirk_link, rvm.neuralgischer_punkt, rvm.links
-- Anzeige erweitert für Karten Plan/Forderungen/Status etc.
, rvm.viel_kfz 
, rvm.massnahmen_blatt, rvm.massnahmen_index, rvm.prio_gesamt
-- Filter
, rvm.netztyp_plan_id, rvm.netztyp_ziel_id, rvm.kategorie_id, rvm.status_id
-- sonstiges
, rvm.restriktionen, rvm.restriktionen_bike_level
, rvm.realisierung, rvm.status_2019, rvm.status_2020, rvm.status_2021, rvm.status_2022, rvm.status_2023, rvm.status_2024, rvm.status_2025
, rvm.status_netzplanung
, rvm.rsv_boolean, rvm.rsv_strecke, rvm.alternative
, rvm.bild, rvm.mapillary_link, rvm.mapillary_img_id , rvm.bezirk_region, rvm.bezirk_nummer, rvm.bezirk_name, rvm.strecke, rvm.massnahmen_kategorie
, rvm.netztyp, rvm.netztyp_id, rvm.plan_netztyp_id, rvm.farbe
, FORMAT_TIMESTAMP('%Y-%m-%dT%H:%M:%SZ', CURRENT_DATETIME()) AS last_updated 
FROM  `carto-dw-ac-yq8go6t4.shared.radlvorrangnetz_app_V07` rv, `carto-dw-ac-yq8go6t4.shared.Masterliste_GoogleDrive_Sync` rvm 
where rv.cartodb_id=rvm.cartodbid_in_liste
order by rv.cartodb_id desc
;
--> radlvorrangnetz_master als Basis für den Export in Carto als Workflow oder in BigQuery
--> offen 2023-12-29: wie bekommen wir die alten geoJSON Dateien erzeugt. radlvorrangnetz_masterliste_Vnn.geojson", "radlvorrangnetz_app_Vnn.geojson"
-------------------------------------------------------------
```
Save for later:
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

### geoJSON Datei erstellen
#### Export als CSV per Carto Workflow
Das ist leider viel zu umständlich!
- https://pinea.app.carto.com/workflows "Export-Master-csv"
- url der csv Datei ist zu finden in BigQuery unter "workflows..." als "WORKFLOW_...._result. Vorschau, Beispiel url https://storage.cloud.google.com/carto-tnt-gcp-europe-west1-export-storage/2a6840c3-ecd6-433b-ac2c-bd3dc6a52686-000000000000.csv
- lokal speichern
- geoJSON umwandeln, wie? 

#### CSV in geoJSON umwandeln - manuell mit QGIS
- QGIS (version 3.34.2-Prizren):
- Strg+Umschlt+T = Menü "Layer" > "Layer hinzufügen" > "Getrennte Textdatei als Layer hinzufügen"
- lokale csv Datei auswählen, (falls nicht vorausgefüllt "Geometrie-KBS" auswählen) > Button unten "Hinzufügen"
- importierten Layer mit rechter Maustaste anklicken
- "Export" > "Objekt speichern als" wählen
- Format GeoJSON ist voreingestellt
- "Dateiname" samt Speicherort wählen
- "Geometrietyp" Linie auswählen!  und OK klicken

#### Nächste Schritte:
- in QGIS ist Gdal enthalten, damit soll die Umwandlung per console gehen: 

`ogr2ogr -f "GeoJSON" output_file_name.geojson input_file_name.csv`

Das ganze sollte am Ende viel viel einfacher gehen. Im Grunde haben wir 3 Quellen:
- googleDrive Sheet "RadlVorrangNetz_Masterliste" mit den Metadaten
- Carto Dataset Tabelle "radlvorranetz" mit den geo Koordinaten
- OSM class:bicycle per overpass turbo Abfrage

Und wir haben 3 Anwendungen:
- Carto Maps: nutzt derzeit dataset "radlvorrangnetz_visualisieren"
- App MunichWays: nutzt derzeit geoJSON Datei "radlvorrangnetz_app_V07.geojson" aus https://www.munichways.de/App/ 
- radwegplanung-muenchen.de: nutzt derzeit "radlvorrangnetz_masterliste_V07.geojson" aus GoogleDrive Ordner "Downloads"

#### Ziel
* Alles ist in der Masterliste enthalten: geodaten aus OSM + OSM Tags + unsere Daten: [Masterliste Reiter "https://docs.google.com/spreadsheets/d/1PZ_4oEh7ycMILtyvlzan2lax4qjPPQeQLvmxTJbDpds/edit?usp=sharing
* automatisiert als geopJSON in Download und im Web / ftp Verzeichnis ablegen.
* Idee 1: als csv per Script in der MunichWays GoogleCloud/BigQuery erzeugen (Björn) und im QGIS radwegplanung-muenchen.de geoJSON erzeugen (Michael) 
* Idee 2: neue Webanwendung macht alles: Masterliste aktualisieren: OSM-Daten + Link zu unseren Daten per MunichWays_ID und geoJSON erzeugen (Florian) 


