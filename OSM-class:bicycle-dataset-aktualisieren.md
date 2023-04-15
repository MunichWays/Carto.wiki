#### Insert von overpass turbo import nach osm_class_bicycle für die Karte

```SQL
truncate table osm_class_bicycle
```

```SQL
insert into osm_class_bicycle (
  cartodb_id, the_geom, id, id_1, name, class_bicycle, smoothness, highway, surface, bicycle, segregated, lit, oneway, cycleway, bicycle_road, oneway_bicycle, width, width_bicycle, cycleway_width
  )
SELECT cartodb_id, the_geom, id, id_1, name, class_bicycle, smoothness, highway, surface, bicycle, segregated, lit, oneway, cycleway, bicycle_road, oneway_bicycle, width, width_bicycle, cycleway_width
FROM public.osm_class_bicycle_2023_04_10
;
```