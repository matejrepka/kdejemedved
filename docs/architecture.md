# Architektúra

1. **Import.** Plánovaný workflow [Refresh bear data](../.github/workflows/refresh.yml) spúšťa Node import každé tri hodiny. Adaptéry v `src/scrapers/` načítavajú a normalizujú zdroje. Slovenský register sídiel v `src/geo/` pomáha nájsť lokality spomenuté v správach.
2. **Moderácia.** Výsledky a používateľské hlásenia sa ukladajú do Supabase. Nové správy čakajú na schválenie. Voliteľná klasifikácia pomáha s návrhom kategórie, súhrnu a lokalít. Ručne uložené skupiny a väzby medzi článkami zachovávajú pôvodné záznamy.
3. **Publikovanie.** [Precompute workflow](../.github/workflows/precompute.yml) kontroluje zmeny každých 15 minút. Node skript pripravuje verejné zoznamy, detaily záznamov, štatistiky a stránky lokalít. Import spúšťa tento prepočet aj na konci svojho behu.
4. **Zobrazenie.** Express a statické súbory sa nasadzujú spolu na Cloudflare Workers. Worker číta publikované dokumenty, vykresľuje HTML a obsluhuje JSON. Mapu v prehliadači vykresľuje Leaflet.

## Strom projektu

| Cesta | Úloha |
| --- | --- |
| [`server.js`](../server.js) | Express, verejné a administračné trasy, serverové vykresľovanie |
| [`public/`](../public/) | HTML, CSS, JavaScript prehliadača a statické súbory |
| [`src/`](../src/) | Import, geokódovanie, moderácia, notifikácie a databázová vrstva |
| [`workers/`](../workers/) | Vstupný bod Cloudflare Workera, adaptéry a HTTP cache |
| [`supabase/`](../supabase/) | SQL schéma a migrácie |
| [`scripts/`](../scripts/) | Zostavenie Workera, predpočty, údržba a kontroly |
| [`test/`](../test/) | Testy spúšťané cez `node --test` |

## Verejné rozhrania

| Trasa | Obsah |
| --- | --- |
| `/`, `/domov` | Mapa a prehľad najnovších záznamov |
| `/varovania`, `/spravy` | Archívy a odkazy na jednotlivé záznamy |
| `/stats`, `/vyskyt-medveda/<slug>` | Predpočítané prehľady |
| `/api/sightings`, `/api/warnings`, `/api/news` | Verejné JSON zoznamy pre web |
| `/api/stats`, `/api/status`, `/feed.xml` | Štatistiky, stav konfigurácie a RSS |

Podrobnosti o obnove a správaní počas prepočtu sú v [návode k verejným dátam](precomputed-data.md).

## Záznamy a zdroje

Mapa zobrazuje schválené hlásenia a varovania s použiteľnou polohou. Článok môže opisovať viac lokalít. Pri spracovaní sa odlišuje dátum udalosti od dátumu publikovania a pri každej položke sa zachováva odkaz na zdroj.

Skupiny hlásení a väzby medzi článkami sú uložené v databáze. Rovnakú udalosť môže pokrývať viac zdrojov. Pri výbere hlavného článku dostávajú prednosť úradné oznámenia a priame alebo miestne zdroje. Podrobnosti o offline správe skupín sú v [návode k predpočtom](precomputed-data.md#zoskupovanie-na-výslovný-pokyn).

Archívy a detaily sú vykreslené na serveri. Schválené záznamy majú stabilné URL aj po vypadnutí z aktuálnych zoznamov. Verejné stránky sú prepojené s dynamickou sitemapou.
