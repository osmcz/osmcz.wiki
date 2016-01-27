Zatím se tahá všechno, pište sem co je zbytečné atd. Pak se to najednou implementuje.
(Kdkoliv editujte tlačítkem `Edit`)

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

### Další poznámky
Chce to promyslet v jakých zoomech zobrazovat co:
např
- 0-10 pouze města a obce (dle velikosti), pohoří...
- 11 přidat MHD
- 13 přida amenity ..
- 18 přidat lavičky, brány a další detaily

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