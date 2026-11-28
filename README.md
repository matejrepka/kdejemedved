<div align="center">
  <img src="public/favicon.png" alt="" width="72" height="72">
  <h1>Kde je Medveď</h1>
  <p><strong>Mapa hláseného výskytu medveďov na Slovensku</strong></p>
  <p>Komunitné pozorovania, verejné upozornenia a správy na jednej mape. Pri každom zázname vidíte dátum, lokalitu a pôvodný zdroj.</p>
  <p>
    <a href="https://www.kdejemedved.sk/"><strong>Otvoriť mapu</strong></a> ·
    <a href="https://www.kdejemedved.sk/varovania">Varovania</a> ·
    <a href="https://www.kdejemedved.sk/nahlas">Nahlásiť výskyt</a> ·
    <a href="docs/README.md">Dokumentácia</a>
  </p>
  <p>
    <a href="https://github.com/matejrepka/kdejemedved/actions/workflows/ci.yml"><img src="https://github.com/matejrepka/kdejemedved/actions/workflows/ci.yml/badge.svg" alt="Stav kontrol v GitHub Actions"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-355f4c" alt="MIT licencia"></a>
  </p>
</div>

<a href="https://www.kdejemedved.sk/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/map-dark.webp">
    <img src="docs/images/map-light.webp" alt="Interaktívna mapa Slovenska s vyhľadávaním lokality, filtrami a značkami hlásení a varovaní">
  </picture>
</a>

## Čo nájdete v aplikácii

- **Mapa výskytu** s vyhľadávaním lokalít, dátumovým filtrom a prepínateľnými mapovými podkladmi.
- **Archív varovaní a správ** s odkazmi na pôvodné zdroje, detailmi záznamov a pokrytím udalosti viacerými článkami.
- **Štatistiky a stránky lokalít** s prehľadom schválených hlásení a varovaní v čase.
- **Formulár na nahlásenie pozorovania** s výberom bodu na mape a následným spracovaním hlásenia.

Mapa poskytuje orientačný prehľad hlásení. Poloha môže byť približná a bod na mape nepotvrdzuje aktuálnu prítomnosť zvieraťa. Pôvod a pravidlá používania údajov sú v [dokumentácii k zdrojom](docs/data-sources.md).

## Spustenie u vás

S Node.js 24 a npm spustite v koreňovom adresári:

```sh
npm ci
npm run dev
```

Otvorte [localhost:3000](http://localhost:3000). Rozhranie a lokálny server sa dajú vyskúšať aj bez účtov či kľúčov. Vlastné dáta, moderáciu a štandardné mapové podklady zapojíte podľa [návodu na vývoj](docs/development.md).

## Ako je projekt postavený

Frontend používa Leaflet a JavaScript. Express obsluhuje verejné stránky a API na Node.js pri vývoji a na Cloudflare Workers v produkcii. GitHub Actions spúšťa import zdrojov do Supabase a pripravuje dokumenty pre mapu, štatistiky a lokality. [Architektúra a tok dát](docs/architecture.md)

## Príspevky a licencia

Chyby a návrhy patria do [GitHub Issues](https://github.com/matejrepka/kdejemedved/issues/new/choose). Návod na prípravu pull requestu je v [CONTRIBUTING.md](CONTRIBUTING.md), kontakt pre bezpečnostné hlásenia v [SECURITY.md](SECURITY.md).

Pôvodný kód a dokumentácia projektu sú dostupné pod [licenciou MIT](LICENSE). Údaje, mapové podklady a ďalšie súčasti tretích strán sa riadia [vlastnými podmienkami](docs/data-sources.md#licencie-a-uvedenie-zdroja).

**English** · Kde je Medveď brings public bear sighting reports, warnings and news together on an interactive map of Slovakia. The interface and project documentation are in Slovak.
