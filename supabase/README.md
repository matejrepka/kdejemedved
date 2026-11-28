# Databáza Supabase

## Nový projekt

V SQL Editore vlastného Supabase projektu otvorte a spustite celý obsah každého súboru v uvedenom poradí. Postup najprv vytvorí základnú schému a potom pridá funkcie používané aktuálnym backendom.

1. [Základná schéma](legacy/supabase-schema.sql). Zahŕňa zmeny 001–004.
2. [005 · Telegram a audit moderácie](legacy/migration-005-telegram-notifications.sql)
3. [006 · Incidenty a lokality varovaní](legacy/migration-006-news-incidents.sql)
4. [007 · E-mailové notifikácie](legacy/migration-007-email-notifications.sql)
5. [008 · Prioritné Telegram notifikácie](legacy/migration-008-priority-telegram.sql)
6. [009 · E-mailové súhrny](legacy/migration-009-email-digests.sql)
7. [010 · Spätná väzba](legacy/migration-010-feedback-submissions.sql)
8. [011 · Verejné snímky a skupiny hlásení](legacy/migration-011-public-snapshots-buckets.sql)
9. Všetky súbory v [`migrations/`](migrations/) v poradí podľa časovej značky v názve.

Server používa `SUPABASE_URL` a `SUPABASE_SERVICE_ROLE_KEY`. Pri projekte s vypnutým automatickým sprístupňovaním tabuliek cez Data API nastavte prístup k aplikačným tabuľkám a príslušným sekvenciám pre `service_role` podľa [dokumentácie Supabase](https://supabase.com/docs/guides/api/securing-your-api#grant-access-explicitly). Prístup cez verejnú aplikáciu obsluhuje server.

Po nastavení premenných v [lokálnom prostredí](../docs/development.md) vytvorte prvé verejné dokumenty:

```sh
npm run precompute:public -- --force
```

Overte `/api/status` a `/api/stats` v bežiacej aplikácii. S prázdnou databázou budú počty nulové. Naplnenie je popísané v [návode na import](../docs/development.md#import-údajov).

## Existujúci projekt

Vychádzajte zo zoznamu už aplikovaných migrácií a použite iba chýbajúce súbory. Staršie inštalácie, ktoré vznikli ešte pred základnou schémou, používajú aj očíslované [migrácie 001–004](legacy/). Po migráciách znovu vynúťte prepočet verejných dokumentov, aby boli pred nasadením dostupné nové štatistiky, lokality a detaily.

[Migrácia z 6. novembra 2026](migrations/20261106205315_atomic_news_warning_locations.sql) pridáva transakčnú výmenu lokalít varovaní. Aplikujte ju pred nasadením backendu a Node importu, ktoré ju používajú. Môže prebehnúť aj pri bežiacej predchádzajúcej verzii aplikácie.

Postup obnovy a nástroje na správu historických skupín sú v [dokumentácii predpočítaných dát](../docs/precomputed-data.md).
