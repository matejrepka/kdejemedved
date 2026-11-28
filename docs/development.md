# Lokálny vývoj

## Spustenie

Použite Node.js 24, rovnako ako GitHub Actions.

```sh
git clone https://github.com/matejrepka/kdejemedved.git
cd kdejemedved
npm ci
npm run dev
```

Na [localhost:3000](http://localhost:3000) sa otvorí mapa, na [localhost:3000/api/status](http://localhost:3000/api/status) je stav konfigurácie. Bez Supabase zostanú zoznamy prázdne a funkcie závislé od databázy, napríklad štatistiky a zápis hlásení, budú nedostupné. Ak nemáte kľúč CARTO, vo filtroch mapy zvoľte klasický podklad OpenStreetMap. Podklady vyžadujú prístup na internet.

## Zapojenie vlastných služieb

1. Skopírujte [`.env.example`](../.env.example) do `.env`. Pre Wrangler použite `.dev.vars` alebo `.env`.
2. Pre dátové a moderačné funkcie vytvorte vývojový Supabase projekt a použite [databázový návod](../supabase/README.md).
3. Po zmene konfigurácie reštartujte proces. S vyplneným `ADMIN_PASSWORD` je rozhranie na [localhost:3000/admin](http://localhost:3000/admin). Prihlasovacie meno je `admin`.

| Premenná | Použitie |
| --- | --- |
| `PORT` | Port Node servera, predvolene `3000` |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | Serverový prístup k vlastnej databáze |
| `CARTO_BASEMAPS_API_KEY` | Štandardné svetlé a tmavé dlaždice CARTO |
| `ADMIN_PASSWORD` | Heslo pre administračné rozhranie |
| `CRON_REFRESH_SECRET` | Autorizácia plánovaného importu údajov |
| `DISABLE_STARTUP_REFRESH` | Hodnota `true` vypne automatický import pri štarte Node servera |
| `OPENROUTER_API_KEY` | Voliteľná klasifikácia správ a kontrola hlásení |
| `SITE_URL` | Verejná adresa potrebná najmä pre odkazy v notifikáciách |

Kľúče a heslá patria do lokálnych súborov s prostredím alebo do tajných premenných príslušnej služby. Na vývoj a skúšanie zápisu používajte vlastnú databázu.

## Import údajov

Lokálny Node import môže pri niektorých zdrojoch použiť Chromium. Pred prvým importom nainštalujte jeho verziu pre Playwright:

```sh
npx playwright install chromium
```

S pripravenou databázou nastavte `DISABLE_STARTUP_REFRESH=false` a reštartujte Node server, prípadne spustite obnovu v administrácii. Keď import dobehne, pripravte verejné dáta cez `npm run precompute:public`. Nové správy čakajú na moderovanie a po schválení sa do predpočítaných pohľadov dostanú pri ďalšom prepočte.

## Kontroly

| Príkaz | Výsledok |
| --- | --- |
| `npm run check` | Syntax JavaScriptu, vložené skripty a SEO šablóny |
| `npm test` | Testy aplikačnej logiky, lokálneho HTTP servera a databázových migrácií |
| `npm run check:worker` | Zostavenie a testy Workera s fiktívnymi dátami a službami |
| `npm run dev:worker` | Lokálny Worker cez Wrangler |

Kontroly v GitHub Actions používajú testovacie údaje a bežia bez produkčných kľúčov. Postup nasadenia je v [návode pre Cloudflare Workers](cloudflare-workers.md).
