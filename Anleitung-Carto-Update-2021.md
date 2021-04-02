## 0. Dataset radlvorrangnetz_masterliste synchronisieren
- In Carto anmelden
- im Reiter oben "Data" radlvorrangnetz_masterliste öffnen
- synchronisieren klicken: unscheinbarer Link oben über den Spaltennamen in blau "sync now"

## 1. Optionale Checks

* Im Dataset radlvorrangnetz_masterliste unten mit dem Schalter von “METADATA” auf “SQL” wechseln.

**1.1 Linie (the_geom) in Carto rv, aber nicht in Masterliste (rvm)**

 oder andersherum (z.B. Zeile wurde in Masterliste versehentlich gelöscht oder überschrieben) 

SQL-Anweisung:
```SQL
select rv.* from radlvorrangnetz rv, radlvorrangnetz_masterliste rvm
where rv.cartodb_id not in (select rvm.cartodbid_in_liste from radlvorrangnetz_masterliste rvm)
```
* Die SQL-Anweisung kopieren und einfügen. Dann auf "APPLY" unten rechts klicken. Es erscheint keine positiv Bestätigung. Wenn unten links kein Fehler angezeigt wird, wurde der SQl-Befehl ausgeführt.

--> erwartet: keine Datensätze gefunden 

**1.2 Doppelte cartodbid_in_liste**

```SQL
SELECT cartodbid_in_liste, COUNT(*)
FROM radlvorrangnetz_masterliste rvm
GROUP BY cartodbid_in_liste
HAVING COUNT(*) > 1
ORDER BY COUNT(*)
```

--> erwartet: nur x Fälle mit null, keine cartodbid_in_liste als Ergebnis
--> Behebung: mehrfache cartodbid_in_liste in der Masterliste löschen 

**1.3 Eintrag ohne Linie**

 (passiert am 11.01.2021)

```SQL
SELECT * FROM radlvorrangnetz where the_geom is null
```

--> erwartet:  keine Datensätze gefunden 

**1.4 Nach evtl. Korrekturen erneut syncronisieren**

Masterliste synchronisieren (unscheinbarer Link in blau "sync now") 

## 2. Update datasets
**2a Update dataset radlvorrangnetz (farbe und netztyp_id)**

für korrekte Anzeige beim Editieren (falls die Farbe in der Masterliste mal geändert wurde)

* Dataset radlvorrangnetz öffnen und unten mit dem Schalter von “METADATA” auf “SQL” wechseln.

SQL-Anweisung:
```SQL
update radlvorrangnetz set farbe=rvm.farbe, netztyp_id=rvm.netztyp_id
FROM radlvorrangnetz_masterliste rvm
where radlvorrangnetz.cartodb_id=rvm.cartodbid_in_liste
```
Die SQL-Anweisung kopieren und einfügen. Dann auf "APPLY" unten rechts klicken. Es erscheint keine positiv Bestätigung. Wenn unten links kein Fehler angezeigt wird, wurde der SQl-Befehl ausgeführt.

**2b Update dataset radlvorrangnetz_visualisieren**

Für einfachere Visualisierungen in Carto wird dieser Layer in vielen Karten verwendet. Er enthält genau die Felder, die für die Layer und deren Pop-Ups in dieser Reihenfolge benötigt werden.

* Dataset radlvorrangnetz_visualisieren öffnen und unten mit dem Schalter von “METADATA” auf “SQL” wechseln.

1. Alle Datensätze in radlvorrangnetz_visualisieren löschen!

```truncate radlvorrangnetz_visualisieren;```

2. Alle Datensätze in radlvorrangnetz_visualisieren einfügen
```SQL
insert into radlvorrangnetz_visualisieren ( 
  cartodb_id, the_geom, strassenansicht_klick_mich, name, strecke, ist_situation, happy_bike_level, soll_massnahmen, massnahmen_kategorie_link
  , beschreibung, munichways_id, status_umsetzung, bezirk_link, neuralgischer_punkt, links
  , netztyp, plan_netztyp_id, mw_rv_strecke, rsv_strecke, viel_kfz, netztyp_id, status_id
  ) 
select 
  rv.cartodb_id, rv.the_geom, rvm.strassenansicht_klick_mich, rvm.name, rvm.strecke, rvm.ist_situation, rvm.happy_bike_level, rvm.soll_massnahmen, rvm.massnahmen_kategorie_link
  , rvm.beschreibung, rvm.munichways_id, rvm.status_umsetzung, rvm.bezirk_link, rvm.neuralgischer_punkt, rvm.links
  , rvm.netztyp, rvm.plan_netztyp_id, rvm.mw_rv_strecke, rvm.rsv_strecke, rvm.viel_kfz, rvm.netztyp_id, rvm.status_id
FROM radlvorrangnetz rv, radlvorrangnetz_masterliste rvm 
where rv.cartodb_id=rvm.cartodbid_in_liste
order by rv.cartodb_id desc
;
```

**2c Update dataset radlvorrangnetz_masterliste_defekt**

bis alle Datalayer umgestellt sind, alles von rvm nach rvm_defekt kopieren

```truncate radlvorrangnetz_masterliste_defekt```

```SQL
insert into radlvorrangnetz_masterliste_defekt ( Sortierung, cartodbid_in_liste, MunichWays_ID, Name, IST_Situation, SOLL_Massnahmen, Massnahmen_Kategorie, Farbe, Happy_Bike_Level, Beschreibung, Bild, Mapillary_Link, Links, Bezirk_Nummer, Bezirk_Region, Bezirk_Name, Neben_BAs, Netztyp, Plan_Netztyp_ID, RSV_Strecke, RSV_Nr, Alternative, Strecke, MW_RV_Strecke, MW_RV_Nr, MW_RV_Zusatz, Kategorie_Gruppe, viel_Kfz, Status_Umsetzung, Status_Datum, Wer_trackt, Realisierung, Zeit_Horizont, Prio_Gesamt, Umfrage_2019, Prio_Sicherheit, Prio_Effizienz, Prio_Machbarkeit, Prio_Netz, Neuralgischer_Punkt, interne_Vermerke, Status_Netzplanung, LHM_Hauptroute_2020, Kategorie_ID, Status_ID, Netztyp_ID, Check_Cartodbid, Strassenansicht_klick_mich, Mapillary_Img_ID, Massnahmen_Kategorie_Link, Bezirk_Link, rsv_boolean ) select rvm.Sortierung, rvm.cartodbid_in_liste, rvm.MunichWays_ID, rvm.Name, rvm.IST_Situation, rvm.SOLL_Massnahmen, rvm.Massnahmen_Kategorie, rvm.Farbe, rvm.Happy_Bike_Level, rvm.Beschreibung, rvm.Bild, rvm.Mapillary_Link, rvm.Links, rvm.Bezirk_Nummer, rvm.Bezirk_Region, rvm.Bezirk_Name, rvm.Neben_BAs, rvm.Netztyp, rvm.Plan_Netztyp_ID, rvm.RSV_Strecke, rvm.RSV_Nr, rvm.Alternative, rvm.Strecke, rvm.MW_RV_Strecke, rvm.MW_RV_Nr, rvm.MW_RV_Zusatz, rvm.Kategorie_Gruppe, rvm.viel_Kfz, rvm.Status_Umsetzung, rvm.Status_Datum, rvm.Wer_trackt, rvm.Realisierung, rvm.Zeit_Horizont, rvm.Prio_Gesamt, rvm.Umfrage_2019, rvm.Prio_Sicherheit, rvm.Prio_Effizienz, rvm.Prio_Machbarkeit, rvm.Prio_Netz, rvm.Neuralgischer_Punkt, rvm.interne_Vermerke, rvm.Status_Netzplanung, rvm.LHM_Hauptroute_2020, rvm.Kategorie_ID, rvm.Status_ID, rvm.Netztyp_ID, rvm.Check_Cartodbid, rvm.Strassenansicht_klick_mich, Mapillary_Img_ID, rvm.Massnahmen_Kategorie_Link, rvm.Bezirk_Link, rvm.rsv_boolean FROM radlvorrangnetz_masterliste rvm
```


## 3. GEO-JSON-Dateien für die App und für GOAT exportieren und auf Webserver ablegen
* Dataset radlvorrangnetz öffnen und unten mit dem Schalter von “METADATA” auf “SQL” wechseln.

### Datei 1: **V04** (Hauptdatei)

```SQL
SELECT rv.cartodb_id, rv.the_geom, rvm.strassenansicht_klick_mich , rvm.name, rvm.strecke, rvm.MW_RV_Strecke, rvm.ist_situation, rvm.happy_bike_level, rvm.soll_massnahmen, rvm.massnahmen_kategorie_link, rvm.beschreibung, rvm.munichways_id , rvm.status_umsetzung, rvm.bezirk_link, rvm.links , rvm.netztyp, rvm.plan_netztyp_id, rvm.farbe, rvm.rsv_strecke, rvm.alternative, rvm.viel_Kfz , rvm.bild, rvm.mapillary_link, rvm.Mapillary_Img_ID , rvm.bezirk_region, rvm.bezirk_nummer, rvm.bezirk_name , rvm.massnahmen_kategorie, rvm.Prio_Gesamt, rvm.Neuralgischer_Punkt , rvm.kategorie_id, rvm.status_id, rvm.netztyp_id, rvm.rsv_boolean, now() last_updated 
FROM radlvorrangnetz rv, radlvorrangnetz_masterliste rvm 
where rv.cartodb_id=rvm.cartodbid_in_liste
order by rv.cartodb_id desc
```

* exportieren als GEO-JSON-Datei und lokal speichern als "**radlvorrangnetz_masterliste_V04.geojson**" (V04 ab 21.03.2021)

### Datei 2a: **App-Datei** (V04 abgespeckt)
Nur die relevanten Felder für die App aus radlvorrangnetz_masterliste plus Geom aus radlvorrangnetz

```SQL
SELECT rv.cartodb_id, rv.the_geom, rvm.name, rvm.strecke, rvm.MW_RV_Strecke, rvm.ist_situation, rvm.happy_bike_level, rvm.soll_massnahmen, rvm.massnahmen_kategorie_link, rvm.beschreibung, rvm.munichways_id, rvm.status_umsetzung, rvm.links, rvm.farbe, rvm.mapillary_img_id, rvm.bezirk_nummer, rvm.bezirk_name, rvm.netztyp_id, now() last_updated
FROM radlvorrangnetz rv, radlvorrangnetz_masterliste rvm 
where rv.cartodb_id=rvm.cartodbid_in_liste and rvm.farbe <> 'grau'
order by rv.cartodb_id desc
``` 

* exportieren als GEO-JSON-Datei und lokal speichern als "**radlvorrangnetz_app_V04.geojson**" (V04 ab 21.03.2021 bereit, verwendet mit App-Version 0.0.9 ab to do .2021)


### Datei 2b: **App-Datei** (V03 abgespeckt)

V03, verwendet mit App-Version 0.0.8)

```SQL
SELECT rv.cartodb_id, rv.the_geom, rvm.name, rvm.strecke, rvm.ist_situation, rvm.happy_bike_level, rvm.soll_massnahmen, rvm.massnahmen_kategorie_link, rvm.beschreibung, rvm.munichways_id, rvm.status_umsetzung, rvm.links, rvm.farbe, mapillary_img_id, rvm.bezirk_nummer, rvm.bezirk_name, rvm.netztyp_id, now() last_updated
FROM radlvorrangnetz rv, radlvorrangnetz_masterliste rvm 
where rv.cartodb_id=rvm.cartodbid_in_liste and rvm.farbe <> 'grau'
order by rv.cartodb_id desc
``` 

* exportieren als GEO-JSON-Datei und lokal speichern als "**radlvorrangnetz_app_V03.geojson**" (app_V03 ab 24.01.2021 bereit, verwendet mit App-Version 0.0.8)

### Upload auf Webserver

* Per FTP-Client (FileZilla) am Webspace in hosteurope anmelden. 
  * Verzeichnis auswählen:  /munways/2/App
  * Lokal exportierte Dateien auswählen (Dateigröße prüfen, sollte ähnlich groß sein)
  * Alle GEO-JSON-Dateien übertragen (bestehende überschreiben)

Diese Dateien werden werden von der MunichWays App und von GOAT automatisch geladen und angezeigt.
* Ablage Web: https://www.munichways.com/munways/2/App/
* App:
  * [Google/Android](https://play.google.com/store/apps/details?id=com.munichways.app)
  * [iPhone/iOS](https://apps.apple.com/us/app/munichways/id1534934984?ign-itsct=apps_box&ign-itscg=30200)
* GOAT: Zur Karte: https://muenchen.open-accessibility.org/
  * Klicke unten auf Layer und wähle „Street Level Quality“ – „Radwegequalität (MunichWays)“

* zusätzlich neueste masterliste in LHM Ordner hochladen
* Ablage Web: https://www.munichways.com/munways/lhm (ftp client: /www/munways/lhm)

### Im Download-Verzeichnis ablegen

Zusätzlich die Datei "**radlvorrangnetz_masterliste_V04.geojson**" in unserem Download-Verzeichnis ablegen (Google Drive unter "Karten-Geodaten" -> "Download").

* Download Ordner Ablage Google-Drive: https://drive.google.com/drive/folders/1u4Q1dyMuB1n0j2_YgQxiK_xfLVC1VYE9?usp=sharing

## 4. PostgreSQL DB auf Rechner mit QGIS-Server updaten

 (erfordert lokale QGIS-Installation mit ogr2ogr und qgis_process!) und Datei "**radlvorrangnetz_masterliste_V04.geojson**" auf dem FTP-Server für die Stadtverwaltung zur Verfügung stellen. Dieser Schritt ist manuell notwendig, bis das Script per cron-Job von einem Server aus gestartet werden kann oder QGIS per API angebunden ist.

* Datei "**radlvorrangnetz_masterliste_V04.geojson**" im lokalen Verzeichnis ablegen. In den Umgebungsvariablen
    - $MW_FTP_USER den FTP-Nutzer für die Stadt eintragen
    - $MW_FTP_PASSWORD das Passwort dieses FTP-Nutzers eintragen
    - $DB_USER den DB-Nutzer für die Datenbank auf radwegplanung-muenchen.de eintragen
    - $DB_PASSWORD das Passwort des DB-Nutzers eintragen.
* Dort das folgende Skript laufen lassen:

```BASH
#!/bin/bash
echo "---------------------------Übertragen auf FTP-Server"
curl --user $MW_FTP_USER:$MW_FTP_PASSWORD --upload-file radlvorrangnetz_masterliste_V04.geojson ftp://wp1023962.server-he.de
echo "---------------------------Konvertieren MultiLineString nach LineString"
qgis_process run qgis:convertgeometrytype --INPUT=radlvorrangnetz_masterliste_V04.geojson --TYPE=2 --OUTPUT=radlvorrangnetz_masterliste_V04.korr.geojson
echo "---------------------------Übertragung zur Datenbank"
ogr2ogr -progress -overwrite -nln "Gesamtnetz_V4" -lco FID=cartodb_id -lco GEOMETRY_NAME=geom -lco SCHEMA=public -lco LAUNDER=NO -nlt LINESTRING -f "PostgreSQL" PG:"host=radwegplanung-muenchen.de port=5432 user=$DB_USER dbname=qgis_mw password=$DB_PASSWORD" radlvorrangnetz_masterliste_V04.korr.geojson
echo "---------------------------Abschluss Übertragung zur Datenbank"
echo "---------------------------Selektiere netztyp 1 (RadlVorrang Strecken)"
ogr2ogr -where "netztyp='1_RadlVorrang-Strecke'" -f "GeoJSON" RVN_netztyp_1.geojson radlvorrangnetz_masterliste_V04.korr.geojson
echo "---------------------------Selektiere netztyp 2 (RadlVorrangnetz)"
ogr2ogr -where "netztyp='2_RadlVorrang-Netz'" -f "GeoJSON" RVN_netztyp_2.geojson radlvorrangnetz_masterliste_V04.korr.geojson
echo "---------------------------Erzeuge Puffer für netztyp 1 (RadlVorrang Strecken)"
qgis_process run qgis:buffer --INPUT=RVN_netztyp_1.geojson --DISTANCE=0.0025 --SEGMENTS=5 --END_CAP_STYLE=0 --JOIN_STYLE=0 --MITER_LIMIT=2 --DISSOLVE=0 --OUTPUT=RVN_Puffer_netztyp_1.geojson 
echo "---------------------------Erzeuge Puffer für netztyp 2 (RadlVorrangNetz)"
qgis_process run qgis:buffer --INPUT=RVN_netztyp_2.geojson --DISTANCE=0.0025 --SEGMENTS=5 --END_CAP_STYLE=0 --JOIN_STYLE=0 --MITER_LIMIT=2 --DISSOLVE=0 --OUTPUT=RVN_Puffer_netztyp_2.geojson
echo "---------------------------Übertrage Puffer zur Datenbank"
ogr2ogr -progress -overwrite -nln RV_Strecken_Abdeckung_200m -lco FID=cartodb_id -lco GEOMETRY_NAME=geom -lco SCHEMA=public -lco LAUNDER=NO -nlt MultiPolygon -f PostgreSQL PG:"host=radwegplanung-muenchen.de port=5432 user=$DB_USER dbname=qgis_mw password=$DB_PASSWORD" RVN_Puffer_netztyp_1.geojson
ogr2ogr -progress -overwrite -nln RV_Netz_Abdeckung_200m -lco FID=cartodb_id -lco GEOMETRY_NAME=geom -lco SCHEMA=public -lco LAUNDER=NO -nlt MultiPolygon -f PostgreSQL PG:"host=radwegplanung-muenchen.de port=5432 user=$DB_USER dbname=qgis_mw password=$DB_PASSWORD" RVN_Puffer_netztyp_2.geojson
echo "---------------------------Abschluss Konvertierung und Übertragung"
```

* Prüfen, ob Import in QGIS geklappt hat (Radwegplanung München (radwegplanung-muenchen.de)

## 5. In Slack veröffentlichen
Im Channel 1-1_karten das erfolgte Update melden. … und feiern!

---------------------------------------------------------------------------------------------

