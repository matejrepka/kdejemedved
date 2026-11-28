# Ako prispieť

Chybu alebo nápad môžete pridať cez [GitHub Issues](https://github.com/matejrepka/kdejemedved/issues/new/choose). Pri chybe pomôžu URL, kroky na zopakovanie a očakávaný výsledok. Pozorovanie medveďa pošlite cez [formulár na webe](https://www.kdejemedved.sk/nahlas), aby prešlo bežným spracovaním.

## Pull request

1. Vytvorte fork a pracovnú vetvu z `main`.
2. Spustite projekt podľa [návodu na vývoj](docs/development.md).
3. Upravte potrebný kód a dokumentáciu. Pri viditeľnej zmene priložte snímku obrazovky.
4. Spustite `npm run check` a `npm test`. Pri zmene Workera alebo jeho konfigurácie spustite aj `npm run check:worker`.
5. V pull requeste stručne opíšte zmenu, spôsob overenia a odkážte na súvisiace issue.

V príkladoch a testoch používajte fiktívne údaje. Pri úpravách importu alebo mapy zachovajte atribúciu pôvodných zdrojov podľa [dokumentácie](docs/data-sources.md).
