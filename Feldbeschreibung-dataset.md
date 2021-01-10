### gesamtnetz V02 --> radlvorrangnetz V03

* munichways_id = munichways_id
* netztyp = netztyp (Werte geändert!: 1_RadlVorang -> 1_RadlVorrang-Strecke, 2_Rad-Vorrang-Netz-Gesamt -> 2_RadlVorrang-Netz, 4_Gesamtnetz -> 4_Alle-Strecken, 3_Kfz-Hauptstraßen --> entfällt, stattdessen neues Feld "viel_KfZ" Ja/Nein)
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

### gelöscht
* quartal

### neu
* plan_netztyp_id (abweichend zukünftig geplant, z.B. nach Brückenbau; Werte 1,2,3,4)
* Mapillary_Link
* cartodbid_in_liste (original Wert aus der Masterliste für Import Checks)
* Strassenansicht_klick_mich (html aus Bild und Mapplary_Link)
* Massnahmen_Kategorie
