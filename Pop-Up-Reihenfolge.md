## Side Panel Caro neu

```html
<div class="CDB-SidePanelContent">
  <div>{{munichways_name}}</div>
  <dl>
    <div>
    <dt>Straßenansicht klick mich</dt>
      <a href="{{munichways_mapillary_link}}" target="_blank"> <img src="https://www.munichways.de/img/Mapillary_Split_Odeonsplatz.png" width="175"></a>
    </div>
    <div>
      <dt>OSM ID:</dt>
      <dd>{{osm_id}}</dd>
      <dt>class_bicycle (Happy Bike Level):</dt>
      <dd>{{class_bicycle}}</dd>
      <dt>OSM  Name:</dt>
      <dd>{{osm_name}}</dd>
      <dt>OSM  Smoothness (Ebenheit):</dt>
      <dd>{{osm_smoothness}}</dd>
      <dt>OSM Surface (Oberfläche):</dt>
      <dd>{{osm_surface}}</dd>
      <dt>OSM bicycle (Erlaubnis):</dt>
      <dd>{{osm_bicycle}}</dd>
      <dt>OSM Highway (Straßentyp):</dt>
      <dd>{{osm_highway}}</dd>
      <dt>OSM Lit (beleuchtet):</dt>
      <dd>{{osm_lit}}</dd>
      <dt>OSM Width (Breite):</dt>
      <dd>{{osm_width}}</dd>
      <dt>OSM Access (Zugang):</dt>
      <dd>{{osm_access}}</dd>
    </div>
    <div>
      <dt>MunichWays ID:</dt>
      <dd>{{munichways_id}}</dd>
      <dt>MunichWays Name:</dt>
      <dd>{{munichways_name}}</dd>
      <dt>Strecken Link:</dt>
      <dd>{{munichways_route_link}}</dd>
      <dt>Ist Radlvorrang Netz:</dt>
      <dd>{{munichways_mw_rv_route}}</dd>
      <dt>Ist Situation:</dt>
      <dd>{{munichways_current}}</dd>
      <dt>Mapillary Link:</dt>
      <dd><a href="{{munichways_mapillary_link}}" target="_blank">Mapillary Straßenansicht</a></dd>
      <dt>Beschreibung:</dt>
      <dd>{{munichways_description}}</dd>
      <dt>Soll Massahmen:</dt>
      <dd>{{munichways_target}}</dd>
      <dt>Massnahmen Kategorie Link:</dt>
      <dd>{{munichways_measure_category_link}}</dd>
      <dt>Netztyp Plan:</dt>
      <dd>{{munichways_net_type_plan}}</dd>
      <dt>Netztyp Ziel:</dt>
      <dd>{{munichways_net_type_target}}</dd>
      <dt>Status Umsetzung:</dt>
      <dd>{{munichways_status_implementation}}</dd>
      <dt>Bezirk Link:</dt>
      <dd>{{munichways_district_link}}</dd>
      <dt>Neuralgischer Punkt:</dt>
      <dd>{{munichways_neuralgic_point}}</dd>
      <dt>Links:</dt>
      <dd>{{munichways_links}}</dd>
    </div>
  </dl>
</div>
```

## Pop-Up Carto alt bis 2023:
Genaue Bezeichnung und Reihenfolge:

### Standard Karte RadlVorrang-Netz

1. name
1. strassenansicht_klick_mich
1. Strecken_Link as Strecke
1. MW_RV_Strecke as IST_RadlVorrangNetz (ungleich '-' = Filter IST RadlVorrang-Netz)
1. Netztyp_Plan
1. Netztyp_Ziel
1. ist_situation
1. happy_bike_level (auch in Legende und Style für die Farbe verwendet)
1. soll_massnahmen
1. massnahmen_kategorie_link as massnahmen_kategorie
1. beschreibung
1. munichways_id
1. status_umsetzung
1. bezirk_link as Bezirk
1. neuralgischer_punkt
1. links

--> 16 Felder

### Erweitert Karte Ziel/Plan/Forderungen, etc
wie Standard plus:

1. viel_kfz
1.  Massnahmen_Blatt
1.  Massnahmen_Index
1.  Prio_Gesamt

--> 21 Felder

### Für Filter
* Netztyp_Plan_ID
* Netztyp_Ziel_ID
* kategorie_id
* status_id

-> **25 Felder gesamt**

### sonstige
, Restriktionen, Restriktionen_Bike_Level
, Realisierung, Status_2019, Status_2020, Status_2021, Status_2022, Status_2023, Status_2024, Status_2025
, Status_Netzplanung
, rsv_boolean, rsv_strecke, alternative
, bild, mapillary_link, Mapillary_Img_ID , bezirk_region, bezirk_nummer, bezirk_name, strecke, massnahmen_kategorie
