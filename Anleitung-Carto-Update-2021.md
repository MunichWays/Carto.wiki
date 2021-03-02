## 0. Dataset radlvorrangnetz_masterliste synchronisieren
- In Carto anmelden
- im Reiter oben "Data" radlvorrangnetz_masterliste öffnen
- synchronisieren klicken: unscheinbarer Link oben über den Spaltennamen in blau "sync now"
## 1. Optionale Checks
### Linie (the_geom) in Carto rv, aber nicht in Masterliste (rvm) oder andersherum (z.B. Zeile wurde in Masterliste versehentlich gelöscht oder überschrieben) 

```SQL
select rv.* from radlvorrangnetz rv, radlvorrangnetz_masterliste rvm
where rv.cartodb_id not in (select rvm.cartodbid_in_liste from radlvorrangnetz_masterliste rvm)
```

--> erwartet: keine Datensätze gefunden 

### Doppelte cartodbid_in_liste

```SQL
SELECT cartodbid_in_liste, COUNT(*)
FROM radlvorrangnetz_masterliste rvm
GROUP BY cartodbid_in_liste
HAVING COUNT(*) > 1
ORDER BY COUNT(*)
```

--> erwartet: nur x Fälle mit null, keine cartodbid_in_liste als Ergebnis
--> Behebung: mehrfache cartodbid_in_liste in der Masterliste löschen 
### Eintrag ohne Linie (passiert am 11.01.2021)

```SQL
SELECT * FROM radlvorrangnetz where the_geom is null
```

--> erwartet:  keine Datensätze gefunden 

### Nach evtl. Korrekturen erneut syncronisieren
Masterliste synchronisieren (unscheinbarer Link in blau "sync now") 

## 2. Update farbe und netztyp_id in radlvorrangnetz für korrekte Anzeige beim Editieren (falls die Farbe in der Masterliste mal geändert wurde)

```SQL
update radlvorrangnetz set farbe=rvm.farbe, netztyp_id=rvm.netztyp_id
FROM radlvorrangnetz_masterliste rvm
where radlvorrangnetz.cartodb_id=rvm.cartodbid_in_liste
```


## 3. GEO-JSON-Dateien für die App und für GOAT exportieren und auf Webserver ablegen
* Dataset radlvorrangnetz öffnen und unten mit dem Schalter von “METADATA” auf “SQL” wechseln.

### Datei 1: **V03** (Hauptdatei)

```SQL
SELECT rv.cartodb_id, rv.the_geom, rvm.strassenansicht_klick_mich , rvm.name, rvm.strecke, rvm.ist_situation, rvm.happy_bike_level, rvm.soll_massnahmen, rvm.massnahmen_kategorie_link, rvm.beschreibung, rvm.munichways_id , rvm.status_umsetzung, rvm.bezirk_link, rvm.links , rvm.netztyp, rvm.plan_netztyp_id, rvm.farbe, rvm.rsv_strecke, rvm.alternative, rvm.viel_Kfz , rvm.bild, rvm.mapillary_link, Mapillary_Img_ID , rvm.bezirk_region, rvm.bezirk_nummer, rvm.bezirk_name , rvm.massnahmen_kategorie, rvm.Prio_Gesamt, rvm.Neuralgischer_Punkt , rvm.kategorie_id, rvm.status_id, rvm.netztyp_id, rvm.rsv_boolean, now() last_updated 
FROM radlvorrangnetz rv, radlvorrangnetz_masterliste rvm 
where rv.cartodb_id=rvm.cartodbid_in_liste
order by rv.cartodb_id desc
```

* exportieren als GEO-JSON-Datei und lokal speichern als "**radlvorrangnetz_masterliste_V03.geojson**" (V03 ab 11.01.2021 bereit, verwendet mit App-Version 0.0.8 ab 24.01.2021)

### Datei 2: **App-Datei** (V03 abgespeckt)
Nur die relevanten Felder für die App aus radlvorrangnetz_masterliste plus Geom aus radlvorrangnetz

```SQL
SELECT rv.cartodb_id, rv.the_geom, rvm.name, rvm.strecke, rvm.ist_situation, rvm.happy_bike_level, rvm.soll_massnahmen, rvm.massnahmen_kategorie_link, rvm.beschreibung, rvm.munichways_id, rvm.status_umsetzung, rvm.links, rvm.farbe, mapillary_img_id, rvm.bezirk_nummer, rvm.bezirk_name, rvm.netztyp_id, now() last_updated
FROM radlvorrangnetz rv, radlvorrangnetz_masterliste rvm 
where rv.cartodb_id=rvm.cartodbid_in_liste and rvm.farbe <> 'grau'
order by rv.cartodb_id desc
``` 

* exportieren als GEO-JSON-Datei und lokal speichern als "**radlvorrangnetz_app_V03.geojson**" (app_V03 ab 24.01.2021 bereit, verwendet mit App-Version 0.0.9 ab nn.nn.2021)

~~### Datei 3: V02~~ nicht mehr ab 01.03.2021

```SQL
~~SELECT rv.the_geom, rv.cartodb_id, rvm.name, rvm.beschreibung description~~
, case when rvm.netztyp='1_RadlVorrang-Strecke' then '1_RadlVorrang'
       when rvm.netztyp='2_RadlVorrang-Netz' then '2_Rad-Vorrang-Netz-Gesamt'
       when rvm.netztyp='4_Alle-Strecke' then '4_Gesamtnetzt'
       else '4_Gesamtnetz' end netztyp
, rvm.munichways_id
, rvm.ist_situation ist, rvm.soll_massnahmen soll, rvm.massnahmen_kategorie_link kategorie, rvm.farbe, rvm.links, rvm.strecke
, '' quartal
, rvm.strassenansicht_klick_mich bild, rvm.bezirk_link ba, rvm.bezirk_region gs, rvm.netztyp_id, rvm.kategorie_id
, rvm.status_umsetzung status, rvm.status_id
, rvm.happy_bike_level, rvm.rsv_strecke, rvm.rsv_boolean
, now() last_updated, rvm.alternative, rvm.mapillary_link
FROM radlvorrangnetz rv, radlvorrangnetz_masterliste rvm
where rv.cartodb_id=rvm.cartodbid_in_liste
order by rv.cartodb_id desc
``` 

~~* exportieren als GEO-JSON-Datei und lokal speichern als “**gesamtnetz_V02.geojson**” (V02 ab 22.11.2020 mit App Version 0.0.7)~~

### Upload auf Webserver

* Per FTP-Client (FileZilla) am Webspace in hosteurope anmelden. 
  * Verzeichnis auswählen:  /munways/2/App
  * Lokal exportierte Dateien auswählen (Dateigröße prüfen, sollte ähnlich groß sein)
  * GEO-JSON-Dateien übertragen (bestehende überschreiben)

Diese Dateien werden werden von der MunichWays App und von GOAT automatisch geladen und angezeigt.
* Ablage Web: https://www.munichways.com//munways/2/App/radlvorrangnetz_masterliste_V03.geojson
* App-Version: Ablage Web: https://www.munichways.com//munways/2/App/radlvorrangnetz_app_V03.geojson
* App:
  * [Google/Android](https://play.google.com/store/apps/details?id=com.munichways.app)
  * [iPhone/iOS](https://apps.apple.com/us/app/munichways/id1534934984?ign-itsct=apps_box&ign-itscg=30200)
* GOAT: Zur Karte: https://muenchen.open-accessibility.org/
  * Klicke unten auf Layer und wähle „Street Level Quality“ – „Radwegequalität (MunichWays)“

### Im Download-Verzeichnis ablegen

Zusätzlich die Datei "**radlvorrangnetz_masterliste_V03.geojson**" in unserem Download-Verzeichnis ablegen (Google Drive unter "Karten-Geodaten" -> "Download").

* Download Ordner Ablage Google-Drive: https://drive.google.com/drive/folders/1u4Q1dyMuB1n0j2_YgQxiK_xfLVC1VYE9?usp=sharing

## 4. PostgreSQL DB auf Rechner mit QGIS-Server updaten (erfordert lokale QGIS-Installation mit ogr2ogr und qgis_process!) und Datei "**radlvorrangnetz_masterliste_V03.geojson**" auf dem FTP-Server für die Stadtverwaltung zur Verfügung stellen. Dieser Schritt ist manuell notwendig, bis das Script per cron-Job von einem Server aus gestartet werden kann oder QGIS per API angebunden ist.

* Datei "**radlvorrangnetz_masterliste_V03.geojson**" im lokalen Verzeichnis ablegen. In den Umgebungsvariablen
    - $MW_FTP_USER den FTP-Nutzer für die Stadt eintragen
    - $MW_FTP_PASSWORD das Passwort dieses FTP-Nutzers eintragen
    - $DB_USER den DB-Nutzer für die Datenbank auf radwegplanung-muenchen.de eintragen
    - $DB_PASSWORD das Passwort des DB-Nutzers eintragen.
* Dort das folgende Skript laufen lassen:

```BASH
#!/bin/bash
echo "---------------------------Übertragen auf FTP-Server"
curl --user $MW_FTP_USER:$MW_FTP_PASSWORD --upload-file radlvorrangnetz_masterliste_V03.geojson ftp://wp1023962.server-he.de
echo "---------------------------Konvertieren MultiLineString nach LineString"
qgis_process run qgis:convertgeometrytype --INPUT=radlvorrangnetz_masterliste_V03.geojson --TYPE=2 --OUTPUT=radlvorrangnetz_masterliste_V03.korr.geojson
echo "---------------------------Übertragung zur Datenbank"
ogr2ogr -progress -overwrite -nln "Gesamtnetz_V3" -lco FID=cartodb_id -lco GEOMETRY_NAME=geom -lco SCHEMA=public -lco LAUNDER=NO -nlt LINESTRING -f "PostgreSQL" PG:"host=radwegplanung-muenchen.de port=5432 user=$DB_USER dbname=qgis_mw password=$DB_PASSWORD" radlvorrangnetz_masterliste_V03.korr.geojson
echo "---------------------------Abschluss Übertragung zur Datenbank"
echo "---------------------------Selektiere netztyp 1 (RadlVorrang Strecken)"
ogr2ogr -where "netztyp='1_RadlVorrang-Strecke'" -f "GeoJSON" RVN_netztyp_1.geojson radlvorrangnetz_masterliste_V03.korr.geojson
echo "---------------------------Selektiere netztyp 2 (RadlVorrangnetz)"
ogr2ogr -where "netztyp='2_RadlVorrang-Netz'" -f "GeoJSON" RVN_netztyp_2.geojson radlvorrangnetz_masterliste_V03.korr.geojson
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

~~## 5. Update gesamtnetz in Carto usocialmaps (alt)~~ nicht mehr ab 01.03.2021
~~Dieser Schritt ist manuell notwendig, bis alle verwendeten Karten auf unserer Homepage auf die neue Umgebung umgezogen sind (Unfallkarte, ...)~~

~~Bis alle Karten auf die neue Version 03 migriert sind, wird das alte dataset gesamtnetz noch aktualisiert~~

~~### Anmelden in Carto mit usocialmaps und radlvorrangnetz_masterliste_V03.geojson hochladen~~  
~~- unter "Data" ggf. von letzter Woche vorhandenes Dataset "radlvorrangnetz_masterliste_V03.geojson" löschen~~
~~- "New Dataset" - "Upload" - "Browse" wählen~~
~~-  Datei auswählen, die im Schritt oben unter Download gespeichert wurde: Google Drive \MunichWays_Dateien_geteilt\Karten-Geodaten\Download~~

~~### Insert von neuen Strecken~~

~~- Dataset "gesamtnetz" öffnen und SQL-Ansicht wählen~~

```SQL
~~insert into gesamtnetz (~~
the_geom,cartodb_id,name,description,netztyp,munichways_id
, ist,soll,kategorie,farbe,links,strecke
, quartal
, bild, ba, gs, netztyp_id, kategorie_id
, status, status_id
, happy_bike_level,rsv_strecke,rsv_boolean
, last_updated, alternative, mapillary_link 
) 
select 
rv.the_geom, rv.cartodb_id, rv.name, rv.beschreibung, rv.netztyp, rv.munichways_id
, rv.ist_situation, rv.soll_massnahmen, rv.massnahmen_kategorie_link, rv.farbe, rv.links, rv.strecke
, null
, rv.strassenansicht_klick_mich, rv.bezirk_link, rv.bezirk_region, rv.netztyp_id, rv.kategorie_id
, rv.status_umsetzung, rv.status_id
, rv.happy_bike_level, rv.rsv_strecke, rv.rsv_boolean
, now(), rv.alternative, rv.mapillary_link 
FROM radlvorrangnetz_masterliste_V03 rv
where rv.cartodb_id not in (select cartodb_id from gesamtnetz)
```


~~### Update ausführen~~

```SQL
UPDATE gesamtnetz SET
the_geom = rv.the_geom
, name = rv.name
, description = rv.Beschreibung
, netztyp = rv.netztyp
, munichways_id = rv.munichways_id
, ist = rv.IST_Situation
, soll = rv.SOLL_Massnahmen
, kategorie = rv.Massnahmen_Kategorie_Link
, farbe = rv.farbe
, links = rv.Links
, strecke = rv.strecke
, quartal = null
, bild = rv.Strassenansicht_klick_mich
, ba = rv.Bezirk_Link
, gs = rv.Bezirk_Region
, netztyp_ID = rv.netztyp_ID
, kategorie_id = rv.kategorie_id
, status = rv.Status_Umsetzung
, status_id = rv.status_id
, happy_bike_level = rv.happy_bike_level  
, rsv_strecke = rv.rsv_strecke
, rsv_boolean = rv.rsv_boolean
, last_updated = NOW()
, alternative = rv.alternative
, mapillary_link = rv.mapillary_link
FROM radlvorrangnetz_masterliste_V03 rv
WHERE gesamtnetz.cartodb_id = rv.cartodb_id
``` 

~~- Prüfung: wenn Änderungen der letzten Woche bekannt sind, müssten sie jetzt sichtbar sein, z.B. neue Strecken~~ 

## 6. In Slack veröffentlichen
Im Channel 1-1_karten das erfolgte Update melden. … und feiern!

---------------------------------------------------------------------------------------------

