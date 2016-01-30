Zatím se tahá všechno, pište sem co je zbytečné atd. Pak se to najednou implementuje.
(Kdykoliv editujte tlačítkem `Edit`)

Souvisí s [issue #4](https://github.com/osmcz/osmcz/issues/4).

### Ikonky
Možno přímo posílat pullrequesty pro soubor https://github.com/osmcz/osmcz/blob/master/js/active-layer.js#L24
(Tlačítko :pencil2: vpravo nahoře)

### Co loadovat z API (pro @pedro042)
Nechceme zobrazit opravdu nikdy: (??? k diskusi)
- přechody: highway=crossroad, highway=crossing
- kolejnice: railway=switch, railway=buffer_stop

Naopak **chceme* loadovat centerpointy plošných objektů (typu školy, kostely,...)

### Co zatím nezobrazovat
Možná ukázat v expertním režimu
- lavičky: amenity=bench
- samotné stromy: natural=tree

### Konfigurační tabulka 
Zadává se minimální a maximální zvětšení, klíč, hodnota a typ záznamu

**Pravidla:**
* zoom od 8 po 25
* klíč je povinný
* prázdná hodnota - platí pro všechny hodnoty klíče
* neprázdná hodnota - platí pouze pro kombinaci klíč/hodnota
* typ - zda se má daná kombinace zahrnout (Include) nebo vyloučit (Exclude)

#### Geografie
min zoom|max zoom|klíč|hodnota|flag
--------|--------|----|-------|----
8|15|place|city|I
9|15|place|town|I
12|15|place|village|I
11|25|natural|peak|I

#### Turistika
min zoom|max zoom|klíč|hodnota|flag
--------|--------|----|-------|----
14|25|information||I
14|17|information|guidepost|E
14|25|operator|cz:KČT
14|25|tourism|viewpoint|I
14|25|tourism|zoo|I
14|25|tourism|theme_park|I
14|25|tourism|museum|I
14|25|tourism|gallery|I
15|25|tourism|attraction|I
18|25|tourism|artwork|I

#### Ubytování
min zoom|max zoom|klíč|hodnota|flag
--------|--------|----|-------|----
15|25|tourism|alpine_hut|I
15|25|tourism|apartment|I
15|25|tourism|hotel|I
15|25|tourism|motel|I
16|25|tourism|hostel|I
16|25|tourism|guest_house|I
16|25|tourism|chalet|I
16|25|tourism|camp_site|I
16|25|tourism|caravan_site|I
16|25|tourism|wilderness_hut|I

#### Obchody
min zoom|max zoom|klíč|hodnota|flag
--------|--------|----|-------|----
18|25|shop||I
18|25|shop|no|E
15|25|shop|department_store|I
15|25|shop|mall|I
15|25|shop|supermarket|I
16|25|shop|bakery|I
16|25|shop|convenience|I
16|25|shop|general|I
16|25|shop|kiosk|I


#### Zařízení
min zoom|max zoom|klíč|hodnota|flag
--------|--------|----|-------|----
17|25|amenity||I
15|25|amenity|college|I
15|25|amenity|kindergarten|I
15|25|amenity|library|I
15|25|amenity|school|I
15|25|amenity|university|I
15|25|amenity|restaurant|I
15|25|amenity|cafe|I
15|25|amenity|bus_station|I
15|25|amenity|charging_station|I
15|25|amenity|fuel|I
15|25|amenity|atm|I
15|25|amenity|clinic|I
15|25|amenity|hospital|I
15|25|amenity|cinema|I
15|25|amenity|planetarium|I
15|25|amenity|theatre|I
15|25|amenity|courthouse|I
15|25|amenity|embassy|I
15|25|amenity|fire_station|I
15|25|amenity|grave_yard|I
15|25|amenity|police|I
15|25|amenity|post_office|I
15|25|amenity|rescue_station|I
15|25|amenity|toilets|I
15|25|amenity|townhall|I

#### Volný čas
min zoom|max zoom|klíč|hodnota|flag
--------|--------|----|-------|----
15|25|leisure||I
15|17|leisure|firepit|E
15|17|leisure|playground|E
15|19|leisure|common|E


#### Doprava - TODO
min zoom|max zoom|klíč|hodnota|flag
--------|--------|----|-------|----
15|25|highway|raceway|I
15|25|highway|services|I
15|25|highway|speed_camera|I
16|25|highway|bus_stop|I
16|25|public_transport|station|I
17|25|public_transport|platform|I

#### Historie
min zoom|max zoom|klíč|hodnota|flag
--------|--------|----|-------|----
15|25|historic||I

#### Umělé objekty
min zoom|max zoom|klíč|hodnota|flag
--------|--------|----|-------|----
15|25|man_made|campanile|I
15|25|man_made|communications_tower|I
15|25|man_made|cross|I
15|25|man_made|monitoring_station|I
15|25|man_made|observatory|I
15|25|man_made|tower|I
15|25|man_made|watermill|I
18|25|man_made|water_well|I
15|25|man_made|works|I

#### Pomoc v nouzi
min zoom|max zoom|klíč|hodnota|flag
--------|--------|----|-------|----
18|25|emergency||I
15|25|emergency|ambulance_station|I

#### Příroda
min zoom|max zoom|klíč|hodnota|flag
--------|--------|----|-------|----
16|25|natural|beach|I
16|25|natural|water|I
16|25|natural|spring|I
16|25|natural|hot_spring|I
16|25|natural|geyser|I
16|25|natural|rock|I
16|25|natural|stone|I
16|25|natural|cave_entrance|I
16|25|denotation|natural_monument|I

#### Letiště
min zoom|max zoom|klíč|hodnota|flag
--------|--------|----|-------|----
15|25|aeroway|aerodrome|I
15|25|aeroway|heliport|I
15|25|aeroway|helipad|I

#### Využití krajiny
min zoom|max zoom|klíč|hodnota|flag
--------|--------|----|-------|----
15|25|landuse|cemetery|I
15|25|landuse|commercial|i
15|25|landuse|farmyard|I
15|25|landuse|military|I
15|25|landuse|recreation_ground|I
15|25|landuse|reservoir|I

#### Armáda
min zoom|max zoom|klíč|hodnota|flag
--------|--------|----|-------|----
15|25|military||I

#### Obecné tagy
(pokud nic výše uvedeného nezabere)

(zařadit i name?)

min zoom|max zoom|klíč|hodnota|flag
--------|--------|----|-------|----
15|25|website||I
15|25|contact:website||I
15|25|wikipedie||I
15|25|description||I
15|25|inscription||I
18|25|opening_hours||I




**TODO:**
- 11 přidat MHD


---> klidně elaborjte či přidejte komentáře ve stylu

~zbycz, 27.2. 12:01: něco si o tom myslím

## Návrh obsahu popupu [#76](https://github.com/osmcz/osmcz/issues/76)

### Struktura

> druh objektu
> 
> **<u>Název objektu</u>**
> 
> - otevírací doba
> - přístupnost pro vozíky (pokud je deklarovaná), asi ikonkou vozíku
> - www stránky
> - kontakty: telefon, email
> - provozovatel
> - odkaz na Wikipedii
> - textová poznámka (`note`, vídám jí u telefoních budek)
> - odkaz na původní OSM bod
> - odkaz na editaci / nahlášení chyby

### Příklady

> supermarket
>
> **<u>Albert</u>**
> 
> **WWW** <http://www.albert.cz/>
>
> **Tel.** +420 800 402 402
>
> **E-mail** info@ahold.cz
>
> **Provozovatel** Ahold a.s.
> 
> *ID [2261816986](http://www.openstreetmap.org/node/2261816986)*

---

> restaurace
>
> **<u>Peter’s Burger</u>**
>
> **Otevírací doba** Po-Pá 10:00-22:00;So 11:00-22:00 (*právě otevřeno*)
> 
> **WWW** <http://burgerpub.cz/>
>
> *ID [2437320833](http://osm.org/node/2437320833)*

---

> pošta
> 
> *ID [296781306](http://osm.org/node/296781306)*