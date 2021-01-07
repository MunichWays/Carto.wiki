### 1. Maßnahmen-Liste (Google Spreadsheet) öffnen

[https://docs.google.com/spreadsheets/d/1PZ_4oEh7ycMILtyvlzan2lax4qjPPQeQLvmxTJbDpds/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1PZ_4oEh7ycMILtyvlzan2lax4qjPPQeQLvmxTJbDpds/edit?usp=sharing)


### 2. Sicherung des Spreadsheets erstellen

Grundsätzlich immer vorher eine Sicherung erstellen:
Menü “Datei” → “Herunterladen als” → “Microsoft Excel (.xslx)” → lokal speichern mit Datum im Dateinamen
Beispiel:  RadlVorrangNetz_Masterliste_20200913.xlsx


### 3. Optional: Suchen und Ersetzen (Strg+H)

Kommas und Zeilenumbrüche machen bei Carto in CSV-Exporten Probleme. CSV-Exporte nutzen wir nur zur Übertragung der Daten von Carto in andere Tools. Deshalb entfernen wir ab und zu diese Zeichen.
ACHTUNG: Nur Spalten mit Fließtext (z.B. “Name”, “Ist”, “Soll”) auswählen, KEINE Spalten mit Links etc.!
Alle Kommas durch Punkte ersetzen
Alle Zeilenumbrüche entfernen


### 4. Datenblatt “Maßnahmen”

Doppelte CartodbID checken: Im Datenblatt “Maßnahmen” nach Spalte “CARTODBID” A-Z sortieren. Anschließend Filter prüfen in Spalte “Check Cartodbid”: es darf nur “leer” und “OK” vorkommen!
Fehlenden Netztyp checken: Filter prüfen, keine Tippfehler, leere Zeilen prüfen 

### 5. Datenblatt carto_import

An den Anfang (vor alle anderen Blätter, ganz nach links) verschieben
Formeln aktualisieren: Erste Zeile kopieren und in alle anderen Zeilen kopieren, z.B. bis Zeile 4.000. 
Das ist wichtig, weil die Verweise auf die Masterliste nicht mehr stimmen, sobald in der Masterliste Zeilen gelöscht oder verschoben werden.

### 6. In Carto wechseln und Sicherung des Dataset erstellen

[https://usocialmaps.carto.com/dashboard/datasets](https://usocialmaps.carto.com/dashboard/datasets)
4. Mit “duplicate datasets” (drei Punkte oben neben “gesamtnetz”) Kopie in Carto erstellen (Carto-ID bleibt erhalten) und umbenennen “rename” mit Datum z.B. “gesamtnetz_20201108” und schließen!

### 7. Masterliste importieren
* ggf. "RadlVorrangNetz_Masterliste" vom letzten import löschen (falls noch vorhanden)
* In Carto "New Dataset" -> "Google Drive" -> "Connect"
* **Den richtigen Datensatz auswählen: "RadlVorrangNetz_Masterliste"** (ist schwer zu finden, runterscrollen)
* Auf "Connect Dataset" klicken
  (Haken bei "Let CARTO automatically guess data types and content on import." ist standardmäßig gesetzt)
* Überprüfen, ob der Import geklappt hat:
  Hat die angezeigte Tabelle ("radlvorrangnetz_masterliste") die richtigen Spaltennamen und plausible Inhalte? , z.B. SELECT count(*) FROM radlvorrangnetz_masterliste sollte gleiche Anzahl wie im Sheet haben
* NICHT “create map” ausführen!
* In der Masterliste das Datenblatt “carto_import” wieder nach rechts verschieben und Blatt “Maßnahmen” aktivieren.

### 8. SQL-Skript ausführen
* In Carto Dataset wieder “gesamtnetz” öffnen und unten den Schalter von “METADATA” auf “SQL” umstellen
* SQL-Update-Statement unten reinkopieren und auf <Apply> klicken


_Update aus der Masterliste dataset gesamtnetz_

_ANFANG SQL-Statement_ 

`
with mappings as (
  select cartodb_id
  , case when kategorie = 'geschützter Radweg' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/geschützter-Radweg:-Variante-Doppelborde" target="_blank">  geschützter Radweg </a>'
    when kategorie = 'unverparkbare Einmündungen' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/Einm%C3%BCndungen-mit-freier-Sicht" target="_blank">  unverparkbare Einmündungen </a>'
  when kategorie = 'sichere Kreuzung' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/Einm%C3%BCndungen-mit-freier-Sicht" target="_blank">  sichere Kreuzung </a>'
  when kategorie = 'durchgehend eingefärbt' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/farbige-Markierungen---durchgehend-eingef%C3%A4rbte-Oberfl%C3%A4che" target="_blank">  durchgehend eingefärbt </a>'
  when kategorie = 'gleichberechtigte Ampelschaltung' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/Ampel-für-Radfahrende" target="_blank"> gleichberechtigte Ampelschaltung </a>'
  when kategorie = 'Einbahnstraße' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/%C3%96ffnung-einer-Einbahnstra%C3%9Fe-f%C3%BCr-Fahrradfahrer" target="_blank"> Einbahnstraße </a>'
  when kategorie = 'Fahrradstraße' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/Fahrradstra%C3%9Fe" target="_blank"> Fahrradstraße</a>'
  when kategorie = 'ebener Radweg'  then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/ebener-Radweg" target="_blank"> ebener Radweg</a>'
  when kategorie =  'grüne Welle' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/gr%C3%BCne-Welle" target="_blank"> grüne Welle</a>'
  when kategorie =  'Dreiviertelinsel' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/Dreiviertelinsel" target="_blank"> Dreiviertelinsel</a>'
  when kategorie =  'Vorfahrt' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/Vorfahrt" target="_blank"> Vorfahrt</a>'
  when kategorie =  'Poller' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/gesch%C3%BCtzter-Radweg:-Variante-Poller" target="_blank"> Poller</a>'
  when kategorie =  'leichte Kurve' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/Komfortable-Kurven" target="_blank"> leichte Kurve</a>'
  when kategorie =  'Kreisverkehr mit Radverkehrsführung' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/Radverkehrsf%C3%BChrung-im-Kreisverkehr" target="_blank"> Kreisverkehr mit Radverkehrsführung</a>'
  when kategorie =  'breiter Radweg' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/breiter-Radweg" target="_blank"> breiter Radweg</a>'
  when kategorie =  'Brücke Unterführung' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/Bruecke" target="_blank"> Brücke Unterführung</a>'
  when kategorie =  'Schranke' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/Schranke" target="_blank"> Schranke</a>'
  when kategorie =  'vorgezogene Aufstellfläche' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/vorgezogene-Aufstellfl%C3%A4che" target="_blank"> vorgezogene Aufstellfläche</a>'
  when kategorie =  'vom Fußverkehr getrennt' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/vom-Fu%C3%9Fverkehr-getrennter-Radweg" target="_blank"> vom Fußverkehr getrennt</a>'
when kategorie =  'fahrradfreundliche Bremsschwellen' then '<a href="https://github.com/MunichWays/bike-infrastructure/wiki/fahrradfreundliche-Bremsschwellen" target="_blank"> fahrradfreundliche Bremsschwellen</a>'
when kategorie =  '' then '<a href="https://www.munichways.com/infrastruktur-elemente/" target="_blank"> Offen - Alle Elemente</a>'
    else kategorie
  end kategorie_link 
, case 
when ba='BA01' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA01 Altstadt-Lehel</a>'
when ba='BA02' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA02 Ludwigsvorstadt-Isarvorstadt</a>'
when ba='BA03' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA03 Maxvorstadt</a>'
when ba='BA04' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA04 Schwabing-West</a>'
when ba='BA05' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA05 Au-Haidhausen</a>'
when ba='BA06' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA06 Sendling</a>'
when ba='BA07' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA07 Sendling-Westpark</a>'
when ba='BA08' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA08 Schwanthalerhöhe</a>'
when ba='BA09' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA09 Neuhausen-Nymphenburg</a>'
when ba='BA10' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA10 Moosach</a>'
when ba='BA11' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA11 Milbertshofen-Am Hart</a>'
when ba='BA12' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA12 Schwabing-Freimann</a>'
when ba='BA13' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA13 Bogenhausen</a>'
when ba='BA14' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA14 Berg am Laim</a>'
when ba='BA15' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA15 Trudering-Riem</a>'
when ba='BA16' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA16 Ramersdorf-Perlach</a>'
when ba='BA17' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA17 Obergiesing-Fasangarten</a>'
when ba='BA18' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA18 Untergiesing-Harlaching</a>'
when ba='BA19' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA19 Thalkirchen-Obersendling-Forstenried-Fürstenried-Solln</a>'
when ba='BA20' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA20 Hadern</a>'
when ba='BA21' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA21 Pasing-Obermenzing</a>'
when ba='BA22' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA22 Aubing-Lochhausen-Langwied</a>'
when ba='BA23' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA23 Allach-Untermenzing</a>'
when ba='BA24' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA24 Feldmoching-Hasenbergl</a>'
when ba='BA25' then '<a href="https://www.munichways.com/bezirksausschuesse/" target="_blank"> 
BA25 Laim</a>'
else ba end ba_link
, case when mapillary_link = '' then bild else 
  '<a href="'||mapillary_link||'" target="_blank"> <img src="'||bild||'" width=175></a>' 
  end bild_link
, case when rsv_strecke is NULL then false when rsv_strecke = '' then false else true end rsv_boolean
, case when ist = '' then NULL else ist end ist_clean
, case when soll = '' then NULL else soll end soll_clean
, case when beschreibung = '' then NULL else beschreibung end description_clean
, case when strecke = '' then NULL else strecke end strecke_clean
, case when links = '' then NULL else links end links_clean
  from radlvorrangnetz_masterliste
)  
UPDATE gesamtnetz SET
munichways_id = imp.munichways_id
, netztyp = imp.netztyp
, netztyp_ID = substring(imp.netztyp,1,1)::int
, name = imp.name
, ist = mappings.ist_clean
, soll = mappings.soll_clean
, kategorie = mappings.kategorie_link
, farbe = imp.farbe
, description = mappings.description_clean
, links = mappings.links_clean
, strecke = mappings.strecke_clean
, quartal = imp.quartal
, bild = mappings.bild_link
, ba = mappings.ba_link
, gs = imp.gs
, kategorie_id = imp.kategorie_id
, status = imp.status
, status_id = imp.status_id
, happy_bike_level = imp.happy_bike_level  
, rsv_strecke = imp.rsv_strecke
, rsv_boolean = mappings.rsv_boolean
, last_updated = NOW()
, alternative = imp.alternative
FROM radlvorrangnetz_masterliste imp
  join mappings mappings on mappings.cartodb_id=imp.cartodb_id
WHERE gesamtnetz.cartodb_id = imp.cartodbid and imp.netztyp in ('1_RadlVorrang', '2_Rad-Vorrang-Netz-Gesamt', '3_Kfz-Hauptstraßen', '4_Gesamtnetz')
`

_ENDE SQL-Statement_

### 9. optional check check_carto_id mit Feld last_updated
Prüfung, ob eine neue Linie in Carto nicht in der Masterliste eingetragen wurde oder eine Zeile wurde in Masterliste versehentlich gelöscht oder überschrieben. 

`select distinct(last_updated) from gesamtnetz`

Erwartung: alle mit aktuellen Datum von heute. wenn NULL fehlen neue Zeilen in der Masterliste. Wenn altes Datum für wenige fehlen 


### 10. GEO-JSON-Dateien für die App und für GOAT exportieren und auf Webserver ablegen
* Dataset gesamtnetz öffnen und unten mit dem Schalter von “METADATA” auf “SQL” wechseln

* `select * from gesamtnetz`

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

### 11. QGIS updaten (erfordert lokale QGIS-Installation mit ogr2ogr!)
* Dataset gesamtnetz öffnen und unten mit dem Schalter von “METADATA” auf “SQL” wechseln
  * select * from gesamtnetz
* exportieren als KML-Datei “gesamtnetz.kml”
* Nur beim ersten Mal: Kopier-Skript-Template (\MunichWays_Dateien_geteilt\Karten-Geodaten\QGIS\qgis_import_template.cmd) herunterladen und anpassen (Dateipfad von ogr2ogr.exe sowie Passwort für Datenbank einfügen)
* KML-Datei im selben Ordner wie Kopier-Skript ablegen
  * ACHTUNG: Skript mit echtem Passwort NICHT in Google Drive ablegen!
* Kopier-Skript ausführen (Doppelklick, Voraussetzung QGIS ist installiert)
* Prüfen, ob Import in QGIS geklappt hat (Radwegplanung München (radwegplanung-muenchen.de))
* Sicherung: “gesamtnetz.kml” hochladen in Google Drive (\MunichWays_Dateien_geteilt\Karten-Geodaten\CartoMaps\Export_save\gesamtnetz.kml)
  * HINWEIS: Einfach die vorhandene Datei überschreiben. Google Drive hat eine automatische Versionsverwaltung, sodass die alte Version immer noch verfügbar bleibt. Das aktuelle Datum muss NICHT dem Dateinamen hinzugefügt werden.

### 12. In Carto Dataset radlvorrangnetz_masterliste wieder löschen
Wenn alles fertig ist, die Import-Tabelle "radlvorrangnetz_masterliste" wieder löschen
(oder vor dem nächsten Import).
Falls mit “duplicate datasets” die Kopien “gesamtnetz_copy” erstellt wurden, auch diese wieder löschen.


### 13. In Slack veröffentlichen
Im Channel 1-1_karten das erfolgte Update melden. … und feiern!
---------------------------------------------------------------------------------------------

