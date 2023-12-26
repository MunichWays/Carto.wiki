ab 2024 wechseln wir schrittweise vom alten Carto account (https://munichways.carto.com, user munichways) zum neuen Carto mit Google BigQuery Integration.
* https://pinea.app.carto.com/
* User mail@munichways.de
* BigQuery: gehe im Hauptmenü links zu "Connections" (Projekt: carto-dw-ac-yq8go6t4)
* klicke auf den Button "Access console", verwende dazu deinen eigenen gmail Benutzer

Aktueller Arbeitsstand:

### 1. Optionale Checks
Im Dataset radlvorrangnetz_masterliste unten mit dem Schalter von “METADATA” auf “SQL” wechseln.
1.1 Linie (the_geom) in Carto rv, aber nicht in Masterliste (rvm)
oder andersherum (z.B. Zeile wurde in Masterliste versehentlich gelöscht oder überschrieben) */
```SQL
select rv.cartodb_id, rv.name, rv.farbe from `carto-dw-ac-yq8go6t4.shared.radlvorrangnetz` rv 
where rv.cartodb_id not in (select cartodbid_in_liste  from `carto-dw-ac-yq8go6t4.shared.RadlVorrangNetzMasterliste` where cartodbid_in_liste >0)
order by rv.cartodb_id
;
```
--> erwartet: keine Datensätze gefunden

/* Doppelte cartodbid_in_liste */
```SQL
SELECT cartodbid_in_liste, COUNT(*)
FROM `carto-dw-ac-yq8go6t4.shared.RadlVorrangNetzMasterliste` rvm
GROUP BY cartodbid_in_liste
HAVING COUNT(*) > 1
ORDER BY COUNT(*)
;
```
--> erwartet: nur x Fälle mit null (10.2023 35 Fälle) aber keine cartodbid_in_liste als Ergebnis --> falls doch Behebung: mehrfache cartodbid_in_liste in der Masterliste löschen

### 2. Update datasets Tabellen
-- 2a Update dataset radlvorrangnetz_visualisieren
```SQL
truncate table `carto-dw-ac-yq8go6t4.shared.radlvorrangnetz_visualisieren`;
```
-- Alle Datensätze in radlvorrangnetz_visualisieren einfügen
```SQL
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
FROM `carto-dw-ac-yq8go6t4.shared.radlvorrangnetz` rv, `carto-dw-ac-yq8go6t4.shared.RadlVorrangNetzMasterliste` rvm 
where rv.cartodb_id=rvm.cartodbid_in_liste
order by rv.cartodb_id desc
;
```
### 3. GEO-JSON-Dateien exportieren
3a: Datei masterliste_V08 (BigQuery neues Format ab 01.2024)

Neu V08 (01.2024): ggf. Zeitformat im Feld last_updated, geojson Formatierung allgemein

```SQL
SELECT rv.cartodb_id, rv.geom, ST_AsGeoJSON(rv.geom) AS geom_geojson, rvm.strassenansicht_klick_mich , rvm.name, rvm.strecke, rvm.MW_RV_Strecke, rvm.ist_situation, rvm.happy_bike_level, rvm.soll_massnahmen, rvm.massnahmen_kategorie_link, rvm.beschreibung, rvm.munichways_id , rvm.status_umsetzung, rvm.bezirk_link, rvm.links , rvm.netztyp, rvm.plan_netztyp_id, rvm.farbe, rvm.rsv_strecke, rvm.alternative, rvm.viel_Kfz , rvm.bild, rvm.mapillary_link, rvm.Mapillary_Img_ID , rvm.bezirk_region, rvm.bezirk_nummer, rvm.bezirk_name , rvm.massnahmen_kategorie
, rvm.Massnahmen_Blatt, rvm.Massnahmen_Index, rvm.Prio_Gesamt, rvm.Neuralgischer_Punkt , rvm.kategorie_id, rvm.status_id, rvm.netztyp_id, rvm.Status_Netzplanung, rvm.rsv_boolean
, rvm.Netztyp_Plan, rvm.Netztyp_Plan_ID, rvm.Netztyp_Ziel, rvm.Netztyp_Ziel_ID
, rvm.Status_2019, rvm.Status_2020, rvm.Status_2021, rvm.Status_2022, rvm.Status_2023, rvm.Status_2024, rvm.Status_2025
, rvm.Restriktionen, rvm.Restriktionen_Bike_Level, rvm.Realisierung
, FORMAT_TIMESTAMP('%Y-%m-%dT%H:%M:%SZ', CURRENT_DATETIME()) AS last_updated 
FROM  `carto-dw-ac-yq8go6t4.shared.radlvorrangnetz` rv, `carto-dw-ac-yq8go6t4.shared.RadlVorrangNetzMasterliste` rvm 
where rv.cartodb_id=rvm.cartodbid_in_liste
order by rv.cartodb_id desc
;
```
--> manuell exportieren geht nur als JSON, lokal speichern als "radlvorrangnetz_masterliste_V08.json" (V08 ab 01.01.2024 per BigQuery)

#### bq query per Google Cloud CLI console
SDK Google Cloud CLI installieren: https://cloud.google.com/sdk/docs/install-sdk?hl=de

bq query --use_legacy_sql=false --format=prettyjson 'Ihre Abfrage hier' > radlvorrangnetz_masterliste_V08.json

``
bq query --use_legacy_sql=false --format=prettyjson SELECT rv.cartodb_id, rv.geom, ST_AsGeoJSON(rv.geom) AS geom_geojson, rvm.strassenansicht_klick_mich , rvm.name, rvm.strecke, rvm.MW_RV_Strecke, rvm.ist_situation, rvm.happy_bike_level, rvm.soll_massnahmen, rvm.massnahmen_kategorie_link, rvm.beschreibung, rvm.munichways_id , rvm.status_umsetzung, rvm.bezirk_link, rvm.links , rvm.netztyp, rvm.plan_netztyp_id, rvm.farbe, rvm.rsv_strecke, rvm.alternative, rvm.viel_Kfz , rvm.bild, rvm.mapillary_link, rvm.Mapillary_Img_ID , rvm.bezirk_region, rvm.bezirk_nummer, rvm.bezirk_name , rvm.massnahmen_kategorie, rvm.Massnahmen_Blatt, rvm.Massnahmen_Index, rvm.Prio_Gesamt, rvm.Neuralgischer_Punkt , rvm.kategorie_id, rvm.status_id, rvm.netztyp_id, rvm.Status_Netzplanung, rvm.rsv_boolean, rvm.Netztyp_Plan, rvm.Netztyp_Plan_ID, rvm.Netztyp_Ziel, rvm.Netztyp_Ziel_ID, rvm.Status_2019, rvm.Status_2020, rvm.Status_2021, rvm.Status_2022, rvm.Status_2023, rvm.Status_2024, rvm.Status_2025, rvm.Restriktionen, rvm.Restriktionen_Bike_Level, rvm.Realisierung, FORMAT_TIMESTAMP('%Y-%m-%dT%H:%M:%SZ', CURRENT_DATETIME()) AS last_updated FROM  `carto-dw-ac-yq8go6t4.shared.radlvorrangnetz` rv, `carto-dw-ac-yq8go6t4.shared.RadlVorrangNetzMasterliste` rvm where rv.cartodb_id=rvm.cartodbid_in_liste order by rv.cartodb_id desc > radlvorrangnetz_masterliste_V08.json
``

--> Error Message:

BigQuery error in query operation: Error processing job 'carto-dw-ac-yq8go6t4:bqjob_r2fc9c18ecdd9d2ad_0000018ca55cd013_1': Access Denied: BigQuery
BigQuery: Permission denied while getting Drive credentials.

Informationen zur Fehlerbehebung:
  Main Account: [thomas.munichways@gmail.com](mailto:thomas.munichways@gmail.com)
  Ressource: carto-dw-ac-yq8go6t4
  Error-URL, Fehlerbehebungs-URL: [console.cloud.google.com/iam-admin/troubleshooter;permissions=iam.serviceAccounts.list;principal=thomas.munichways@gmail.com;resources=%2F%2Fcloudresourcemanager.googleapis.com%2Fprojects%2Fcarto-dw-ac-yq8go6t4/result](mailto:console.cloud.google.com/iam-admin/troubleshooter;permissions=iam.serviceAccounts.list;principal=thomas.munichways@gmail.com;resources=%2F%2Fcloudresourcemanager.googleapis.com%2Fprojects%2Fcarto-dw-ac-yq8go6t4/result)

--> Berechtigung anfragen per mail an support@carto.com 