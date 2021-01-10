### 1. Sicherung des Dataset radlvorrangnetz erstellen

[https://munichways.carto.com/dataset/radlvorrangnetz](https://munichways.carto.com/dataset/radlvorrangnetz)
exportieren als GEO-JSON-Datei und lokal speichern als “radlvorrangnetz_JJJJMMTT.geojson”

### 2. optional checks
Prüfung, ob eine neue Linie in Carto nicht in der Masterliste eingetragen wurde oder eine Zeile wurde in Masterliste versehentlich gelöscht oder überschrieben. 

`select rv.* from radlvorrangnetz rv, radlvorrangnetz_masterliste rvm
where rv.cartodb_id not in (select rvm.cartodbid_in_liste from radlvorrangnetz_masterliste rvm)`


Erwartung: keine Datensätze gefunden 


### 3. GEO-JSON-Dateien für die App und für GOAT exportieren und auf Webserver ablegen
* Dataset radlvorrangnetz öffnen und unten mit dem Schalter von “METADATA” auf “SQL” wechseln

* `SELECT rv.cartodb_id, rv.the_geom, rvm.strassenansicht_klick_mich , rvm.name, rvm.strecke, rvm.ist_situation, rvm.happy_bike_level, rvm.soll_massnahmen, rvm.massnahmen_kategorie_link, rvm.beschreibung, rvm.munichways_id , rvm.status_umsetzung, rvm.bezirk_link, rvm.links , rvm.netztyp, rvm.plan_netztyp_id, rvm.farbe, rvm.rsv_strecke, rvm.alternative, rvm.viel_Kfz , rvm.bild, rvm.mapillary_link , rvm.bezirk_region, rvm.bezirk_nummer, rvm.bezirk_name , rvm.massnahmen_kategorie, rvm.Prio_Gesamt, rvm.Neuralgischer_Punkt , rvm.kategorie_id, rvm.status_id, rvm.netztyp_id, rvm.rsv_boolean, now() last_updated 
FROM radlvorrangnetz rv, radlvorrangnetz_masterliste rvm 
where rv.cartodb_id=rvm.cartodbid_in_liste
order by rv.cartodb_id`

* exportieren als GEO-JSON-Datei und lokal speichern als “radlvorrangnetz_V03.geojson” (V03 ab 11.01.2021 bereit, verwendet mit App Version tbd ) 

V02

* `SELECT rv.the_geom, rv.cartodb_id, rvm.name, rvm.beschreibung description, rvm.netztyp, rvm.munichways_id
, rvm.ist_situation ist, rvm.soll_massnahmen soll, rvm.massnahmen_kategorie_link kategorie, rvm.farbe, rvm.links, rvm.strecke
, '' quartal
, rvm.strassenansicht_klick_mich bild, rvm.bezirk_link ba, rvm.bezirk_region gs, rvm.netztyp_id, rvm.kategorie_id
, rvm.status_umsetzung status, rvm.status_id
, rvm.happy_bike_level, rvm.rsv_strecke, rvm.rsv_boolean
, now() last_updated, rvm.alternative, rvm.mapillary_link
FROM radlvorrangnetz rv, radlvorrangnetz_masterliste rvm
where rv.cartodb_id=rvm.cartodbid_in_liste
order by rv.cartodb_id`

* exportieren als GEO-JSON-Datei und lokal speichern als “gesamtnetz_V02.geojson” (V02 ab 22.11.2020 mit App Version 0.0.7)

* Per FTP-Client (FileZilla) am Webspace in hosteurope anmelden. 
  * Verzeichnis auswählen:  /munways/2/App
  * Lokal exportierte Dateien auswählen (Dateigröße prüfen, sollte ähnlich groß sein)
  * GEO-JSON-Dateien übertragen (bestehende überschreiben)

Diese Dateien werden werden von der MunichWays App und von GOAT automatisch geladen und angezeigt.
* App:
  * [Google/Android](https://play.google.com/store/apps/details?id=com.munichways.app)
  * [iPhone/iOS](https://apps.apple.com/us/app/munichways/id1534934984?ign-itsct=apps_box&ign-itscg=30200)
* GOAT: Zur Karte: https://muenchen.open-accessibility.org/
  * Klicke unten auf Layer und wähle „Street Level Quality“ – „Radwegequalität (MunichWays)“

### 4. QGIS updaten (erfordert lokale QGIS-Installation mit ogr2ogr!)
Dieser Schritt ist manuell notwendig bis das Script per cron-Job von einem Server aus gestartet werden kann oder QGIS per API angebunden ist.

* Dataset gesamtnetz öffnen und unten mit dem Schalter von “METADATA” auf “SQL” wechseln
  * `SELECT rv.the_geom, rv.cartodb_id, rvm.munichways_id
, rvm.name, rvm.ist_situation, rvm.soll_massnahmen, rvm.massnahmen_kategorie, rvm.farbe, rvm.happy_bike_level, rvm.beschreibung
, rvm.netztyp, rvm.plan_netztyp_id, rvm.rsv_strecke, rvm.alternative, rvm.strecke
, rvm.bild, rvm.mapillary_link, rvm.links
, rvm.bezirk_region, rvm.bezirk_nummer, rvm.bezirk_name, rvm.status_umsetzung
, rvm.kategorie_id, rvm.status_id, rvm.netztyp_id, rvm.rsv_boolean, rvm.strassenansicht_klick_mich, rvm.massnahmen_kategorie_link, rvm.bezirk_link
, now() laslast_updated
FROM radlvorrangnetz rv, radlvorrangnetz_masterliste rvm
where rv.cartodb_id=rvm.cartodbid_in_liste`

* exportieren als KML-Datei “radlvorrangnetz.kml”
* Nur beim ersten Mal: Kopier-Skript-Template (\MunichWays_Dateien_geteilt\Karten-Geodaten\QGIS\qgis_import_template.cmd) herunterladen und anpassen (Dateipfad von ogr2ogr.exe sowie Passwort für Datenbank einfügen)
* KML-Datei im selben Ordner wie Kopier-Skript ablegen
  * ACHTUNG: Skript mit echtem Passwort NICHT in Google Drive ablegen!
* Kopier-Skript ausführen (Doppelklick, Voraussetzung QGIS ist installiert)
* Prüfen, ob Import in QGIS geklappt hat (Radwegplanung München (radwegplanung-muenchen.de)

### 5. Update farbe in radlvorrangnetz für korrekte Aneige beim editiern

`update radlvorrangnetz set farbe=rvm.farbe
FROM radlvorrangnetz_masterliste rvm
where radlvorrangnetz.cartodb_id=rvm.cartodbid_in_liste`


### 6. Update gesamtnetz in Carto usocialmaps (alt)
Dieser Schritt ist manuell notwendig bis alle verwendeten Karten auf unserer Homepage auf die neue Umgebung umgezogen sind (Unfallkarte, ...)

Bis alle Karten auf die neue Version 03 migriert sind, wird das alte dataset gesamtnetz noch aktualisiert
- radlvorrangnetz_V03.geojson im alten Account usocialmaps hochladen
- update ausführren:

`UPDATE gesamtnetz SET
munichways_id = imp.munichways_id
, netztyp = imp.netztyp
, netztyp_ID = imp.netztyp_ID
, name = imp.name
, ist = imp.IST_Situation
, soll = imp.SOLL_Massnahmen
, kategorie = imp.Massnahmen_Kategorie_Link
, farbe = imp.farbe
, description = imp.Beschreibung
, links = imp.Links
, strecke = imp.strecke
, bild = imp.Strassenansicht_klick_mich
, ba = imp.Bezirk_Link
, gs = imp.Bezirk_Region
, kategorie_id = imp.kategorie_id
, status = imp.Status_Umsetzung
, status_id = imp.status_id
, happy_bike_level = imp.happy_bike_level  
, rsv_strecke = imp.rsv_strecke
, rsv_boolean = imp.rsv_boolean
, last_updated = NOW()
, alternative = imp.alternative
FROM radlvorrangnetz_V03 imp
WHERE gesamtnetz.cartodb_id = imp.cartodbid_in_liste`


### 7. In Slack veröffentlichen
Im Channel 1-1_karten das erfolgte Update melden. … und feiern!
---------------------------------------------------------------------------------------------

