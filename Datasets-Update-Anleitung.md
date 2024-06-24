# Carto neu: jeden Sonntag ca. 20:00 Uhr
Wir ziehen im laufe 2024 zum neuen Carto um.
* altes Carto bis 2023: https://munichways.carto.com/
* neues Carto ab 2024: https://pinea.app.carto.com/

Mit Einführung der [Webanwendung Masterliste](https://github.com/MunichWays/masterliste/wiki) im Februar 2024 pflegen wir Strecken nur noch in OSM mit dem Tag [`class:bicycle`](https://www.munichways.de/osm/) und nicht mehr in Carto, d.h. neue und geänderte Linien/Strecken werden in OSM geändert und ggf. mit den zusätzlichen Informationen in der Masterliste gemapped/verknüpft. 

## Daten aus OSM + Masterliste aktualisieren
### IST_RadlVorrangNetz_MunichWays_V20.geojson
* siehe https://github.com/MunichWays/masterliste/wiki/GeoJSON-Datei-erstellen

### Carto neu aktualisieren
* gehe zu neues Carto ab 2024: https://pinea.app.carto.com/
* gehe zu Menü **"Data explorer"**
* klicke auf den blauen Button oben rechts **"Import Data"**
* lade die zuvor erstellte Datei **"IST_RadlVorrangNetz_MunichWays_V20.geojson"**
* wähle Verzeichnis "CARTO Data Warewhouse " > "organization data" > **"shared"**
* folge den Anweisungen, die bestehende Datei wird überschrieben

### RadlNavi: OSM-Daten aktualisieren
siehe: https://github.com/MunichWays/radlnavi/wiki#osm-daten-aktualisieren

### In Slack veröffentlichen
Im Channel 1-1_karten das erfolgte Update melden. … und feiern!
[Slack Channel 1-1_karten](https://app.slack.com/client/TEEE4HJ83/CEDR3EVA4)

--------------------------------
***


### Optionale Checks
- [Karte OSM-Carto-Abgleich](https://pinea.app.carto.com/map/18d68cf1-e4cf-454d-8fcc-c24b37e2f438)
#### doppelt gemappt OSM<>Masterliste
Jede OSM ID darf nur genau einer MunichWays_ID zugeordnet sein. Sonst wird es auf unseren Karten evtl. falsch angezeigt (falsche Farbe, falsche Netzkategorie, etc.).
```SQL
SELECT count(1) FROM `carto-dw-ac-yq8go6t4.shared.IST_RadlVorrangNetz_MunichWays_V20`
where munichways_id like '%,%';
--> 2024-04-26: 402 doppelte
--> 2024-04-29: 275 doppelte
--> 2024-04-30:  98 doppelte
--> 2024-05-03:  12 doppelte
--> 2024-05-03:  6 doppelte
SELECT munichways_id, osm_id, osm_name, munichways_name, munichways_happy_bike_level FROM `carto-dw-ac-yq8go6t4.shared.IST_RadlVorrangNetz_MunichWays_V20`
where munichways_id like '%,%';
--> OSM 340783841 Paul-Gerhardt-Allee und 80819304 Kaiserstraße wollen sich nicht bereinigen lassen.   
```
Sollte nahe Null sein. Sonst identifizieren und mit der Masterlisten App korrigieren.
- gehe zu [BigQuery](https://github.com/MunichWays/Carto/wiki/BigQuery-Update%E2%80%90Anleitung)
- [direkter Link zur Abfrage](https://console.cloud.google.com/bigquery?sq=672509287015:cb7bb12e932f4d53aa3a00e6f46f2ce2)

## Parallelbetrieb 2024
Wir werden die alten Karten in Carto 2023 noch eine Weile aktualisieren. Ziel ist es alles über OSM und die Masterliste zu machen. 

Stand 05.2024: Im neuen Carto sind die neuen Daten aus OSM plus Masterliste bereits mit dem Layer "Alle Strecken" vorhanden. Vor allem für die alten Netzansichten (Ist-/Plan-/Zielnetz) werden noch die alten Carto basierten Daten angezeigt. 
### Optional von Carto 2023 nach Carto neu 2024 
Nur wenn doch noch an den alten Carto Linien geändert würde.
* für die Karte OSM-Abgleich bei Bedarf die alten Carto Linien und Änderungen der Texte aus der Masterliste für die alten Carto basierten Layer aktualisieren.
* radlvorrangnetz_visualisieren in Caro alt 1:1 als geojson exportien und im neuen Carto importieren, bestehende Tabelle überschreiben

--> mehr Infos und Anleitungen im Wiki: [BigQuery Update‐Anleitung](https://github.com/MunichWays/Carto/wiki/BigQuery-Update%E2%80%90Anleitung)

Was nicht geht:
BigQuery im neuen Carto kann zwar die Masterliste automatisch syncronisieren aber keine geoJSON Dateien syncronisieren. Das kann nur in Carto neu manuell importiert werden. Export als geoJSON geht auch nicht. 

# Carto alt: jeden 1. Sonntag im Monat
siehe https://github.com/MunichWays/Carto/wiki/Carto-alt:-Datasets-Update-Anleitung