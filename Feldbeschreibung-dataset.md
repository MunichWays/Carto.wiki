### radlvorrangnetz_masterliste_V06.geojson
Änderung: ab 01.05.2022: Neue Felder: **Massnahmen_Blatt**, **Massnahmen_Index** (aus REM-Kriterien: https://drive.google.com/drive/folders/1G8e9e_gKU5WQS6M8YMnbAdzrb0AYcmkA )

Relevante Felder aus radlvorrangnetz_masterliste plus Geom aus radlvorrangnetz:

rv.cartodb_id, rv.the_geom, rvm.strassenansicht_klick_mich , rvm.name, rvm.strecke, rvm.MW_RV_Strecke, rvm.ist_situation, rvm.happy_bike_level, rvm.soll_massnahmen, rvm.massnahmen_kategorie_link, rvm.beschreibung, rvm.munichways_id , rvm.status_umsetzung, rvm.bezirk_link, rvm.links , rvm.netztyp, rvm.plan_netztyp_id, rvm.farbe, rvm.rsv_strecke, rvm.alternative, rvm.viel_Kfz , rvm.bild, rvm.mapillary_link, rvm.Mapillary_Img_ID , rvm.bezirk_region, rvm.bezirk_nummer, rvm.bezirk_name , rvm.massnahmen_kategorie
, **rvm.Massnahmen_Blatt**, **rvm.Massnahmen_Index**, rvm.Prio_Gesamt, rvm.Neuralgischer_Punkt , rvm.kategorie_id, rvm.status_id, rvm.netztyp_id, rvm.Status_Netzplanung, rvm.rsv_boolean
, rvm.Netztyp_Plan, rvm.Netztyp_Plan_ID, rvm.Netztyp_Ziel, rvm.Netztyp_Ziel_ID
, now() last_updated 

- Ablage Web: https://www.munichways.com//munways/2/App/radlvorrangnetz_masterliste_V06.geojson
- Download Ordner Ablage Google-Drive: https://drive.google.com/drive/folders/1u4Q1dyMuB1n0j2_YgQxiK_xfLVC1VYE9?usp=sharing     
 
### radlvorrangnetz_masterliste_V05.geojson

Änderung: ab 18.04.2022: Neue Felder **Netztyp_Plan**, **Netztyp_Ziel**, **Netztyp_Plan_ID**, **Netztyp_Ziel_ID**
* 1_Rad-Ring
* 2_Rad-Schnell-Verbindung
* 3_Rad-Vorrang-Radiale
* 3_Rad-Vorrang-Tangente
* 4_Rad-Bezirks-Verbindung
* 5_Anbindung-Alle-Wege

Diese Felder werden die bisherigen Felder netztyp und plan_netztyp_id ablösen. In V05 werden die alten Felder noch geliefert.

Relevante Felder aus radlvorrangnetz_masterliste plus Geom aus radlvorrangnetz:

rv.cartodb_id, rv.the_geom, rvm.strassenansicht_klick_mich , rvm.name, rvm.strecke, **rvm.MW_RV_Strecke**, rvm.ist_situation, rvm.happy_bike_level, rvm.soll_massnahmen, rvm.massnahmen_kategorie_link, rvm.beschreibung, rvm.munichways_id , rvm.status_umsetzung, rvm.bezirk_link, rvm.links 
 , **Netztyp_Plan**, **Netztyp_Ziel**, **Netztyp_Plan_ID**, **Netztyp_Ziel_ID**, rvm.netztyp, rvm.plan_netztyp_id 
 , rvm.farbe, rvm.rsv_strecke, rvm.alternative, rvm.viel_Kfz , rvm.bild, rvm.mapillary_link , Mapillary_Img_ID 
 , rvm.bezirk_region, rvm.bezirk_nummer, rvm.bezirk_name , rvm.massnahmen_kategorie 
 , rvm.Prio_Gesamt, rvm.Neuralgischer_Punkt , rvm.kategorie_id, rvm.status_id, rvm.netztyp_id, rvm.rsv_boolean, now() last_updated

### radlvorrangnetz_masterliste_V04.geojson

Änderung: ab 21.03.2021 mit Feld **rvm.MW_RV_Strecke**

MW_RV_Strecke ist das neue Feld für hervorzuhebende gute Strecken im ist (IST RadlVorrang MunichWays).

relevante Felder aus radlvorrangnetz_masterliste plus Geom aus radlvorrangnetz

rv.cartodb_id, rv.the_geom, rvm.strassenansicht_klick_mich , rvm.name, rvm.strecke, **rvm.MW_RV_Strecke**, rvm.ist_situation, rvm.happy_bike_level, rvm.soll_massnahmen, rvm.massnahmen_kategorie_link, rvm.beschreibung, rvm.munichways_id , rvm.status_umsetzung, rvm.bezirk_link, rvm.links , rvm.netztyp, rvm.plan_netztyp_id, rvm.farbe, rvm.rsv_strecke, rvm.alternative, rvm.viel_Kfz , rvm.bild, rvm.mapillary_link , Mapillary_Img_ID , rvm.bezirk_region, rvm.bezirk_nummer, rvm.bezirk_name , rvm.massnahmen_kategorie, rvm.Prio_Gesamt, rvm.Neuralgischer_Punkt , rvm.kategorie_id, rvm.status_id, rvm.netztyp_id, rvm.rsv_boolean, now() last_updated

### radlvorrangnetz_app_V03.geojson und radlvorrangnetz_app_V04.geojson

radlvorrangnetz_app_V04.geojson plus Feld **rvm.MW_RV_Strecke**  ab 21.03.2021 

relevante Felder für die App aus radlvorrangnetz_masterliste plus Geom aus radlvorrangnetz

rv.cartodb_id, rv.the_geom, rvm.name, rvm.strecke, **rvm.MW_RV_Strecke**, rvm.ist_situation, rvm.happy_bike_level, rvm.soll_massnahmen, rvm.massnahmen_kategorie_link, rvm.beschreibung, rvm.munichways_id, rvm.status_umsetzung, rvm.links, rvm.farbe, mapillary_img_id, rvm.bezirk_nummer, rvm.bezirk_name, rvm.netztyp_id, last_updated

Nicht enthalten:

~~, rvm.strassenansicht_klick_mich, rvm.bezirk_link, rvm.netztyp, rvm.plan_netztyp_id, rvm.rsv_strecke, rvm.alternative, rvm.viel_Kfz, rvm.bild~~
~~, rvm.mapillary_link, rvm.bezirk_region, rvm.Prio_Gesamt, rvm.Neuralgischer_Punkt, rvm.kategorie_id, rvm.status_id, rvm.rsv_boolean~~

###  ~~radlvorrangnetz_V03.geojson~~ 

nicht benötigt, enthält 1:1 das dataset radlvorrangnetz mit den geodaten plus cartodb_id, name, farbe und netztyp_id

Diese Daten sind direkt bei Carto erhältlich, weil das dataset radlvorrangnetz öffenlich (public) ist.

- https://munichways.carto.com/datasets
- https://munichways.carto.com/tables/radlvorrangnetz/public

### Masterliste alle Felder aus der GoogleDrive Tabelle

rvm.Sortierung, rvm.cartodbid_in_liste, rvm.MunichWays_ID, rvm.Name, rvm.IST_Situation, rvm.SOLL_Massnahmen, rvm.Massnahmen_Kategorie, rvm.Farbe, rvm.Happy_Bike_Level, rvm.Beschreibung, rvm.Bild, rvm.Mapillary_Link, rvm.Links, rvm.Bezirk_Nummer, rvm.Bezirk_Region, rvm.Bezirk_Name, rvm.Neben_BAs, rvm.Netztyp, rvm.Plan_Netztyp_ID, rvm.RSV_Strecke, rvm.RSV_Nr, rvm.Alternative, rvm.Strecke, rvm.MW_RV_Strecke, rvm.MW_RV_Nr, rvm.MW_RV_Zusatz, rvm.Kategorie_Gruppe, rvm.viel_Kfz, rvm.Status_Umsetzung, rvm.Status_Datum, rvm.Wer_trackt, rvm.Realisierung, rvm.Zeit_Horizont, rvm.Prio_Gesamt, rvm.Umfrage_2019, rvm.Prio_Sicherheit, rvm.Prio_Effizienz, rvm.Prio_Machbarkeit, rvm.Prio_Netz, rvm.Neuralgischer_Punkt, rvm.interne_Vermerke, rvm.Status_Netzplanung, rvm.LHM_Hauptroute_2020, rvm.Kategorie_ID, rvm.Status_ID, rvm.Netztyp_ID, rvm.Check_Cartodbid, rvm.Strassenansicht_klick_mich, Mapillary_Img_ID, rvm.Massnahmen_Kategorie_Link, rvm.Bezirk_Link, rvm.rsv_boolean

**in Matserliste aber nicht in radlvorrangnetz_masterliste_V04.geojson**

rvm.Sortierung, rvm.cartodbid_in_liste, rvm.Neben_BAs, rvm.RSV_Nr, rvm.MW_RV_Nr, rvm.MW_RV_Zusatz, rvm.Kategorie_Gruppe, rvm.Status_Datum, rvm.Wer_trackt, rvm.Realisierung, rvm.Zeit_Horizont, rvm.Umfrage_2019, rvm.Prio_Sicherheit, rvm.Prio_Effizienz, rvm.Prio_Machbarkeit, rvm.Prio_Netz, rvm.interne_Vermerke, rvm.Status_Netzplanung, rvm.LHM_Hauptroute_2020 **, Restriktionen, Restriktionen_Bike_Level** , rvm.Check_Cartodbid

--------------------------------------

### 2021-01-13: Migration gesamtnetz V02 --> radlvorrangnetz / radlvorrangnetz_masterliste V03

* munichways_id = munichways_id
* netztyp = netztyp (Werte geändert!: 1_RadlVorrang -> 1_RadlVorrang-Strecke, 2_Rad-Vorrang-Netz-Gesamt -> 2_RadlVorrang-Netz, 4_Gesamtnetz -> 4_Alle-Strecken, 3_Kfz-Hauptstraßen --> entfällt, stattdessen neues Feld "viel_KfZ" Ja/Nein)
* netztyp_ID = netztyp_ID (1,2,4)
* name = name
* ist = **IST_Situation**
* soll = **SOLL_Massnahmen**
* kategorie = **Massnahmen_Kategorie_Link** (zusätzlich gibt es Massnahmen_Kategorie mit dem Text)
* farbe = farbe
* description = **Beschreibung**
* links = Links
* strecke = strecke
* bild = **Strassenansicht_klick_mich** (Feld "Bild" gibt es auch noch und enthält nun oft nur die Adresse/Internetlink zum Bild)
* ba = **Bezirk_Link**
* gs = **Bezirk_Region**
* kategorie_id = kategorie_id
* status = **Status_Umsetzung**
* status_id = status_id
* happy_bike_level = happy_bike_level
* rsv_strecke = rsv_strecke
* rsv_boolean = rsv_boolean
* last_updated = NOW()
* alternative = alternative

#### gelöscht
* quartal

#### neu
* plan_netztyp_id (abweichend zukünftig geplant, z.B. nach Brückenbau; Werte 1,2,3,4)
* Mapillary_Link
* Strassenansicht_klick_mich (html aus Bild und Mapplary_Link, in V02 Feld Bild)
* Massnahmen_Kategorie, rvm.kategorie_id
* rvm.bezirk_region, rvm.bezirk_nummer, rvm.bezirk_name
* rvm.Prio_Gesamt, rvm.Neuralgischer_Punkt (Maßnahmen Priorität für die Umsetzung)
* rvm.viel_Kfz (Ja/Nein V02 Netztyp Kfz-Hauptstraße oder höher)