# Přímý přístup k DB pouze pro čtení (jen SELECT)

Použij kdykoli má agent přímý přístup k databázi: SQL klient nebo konzole, JDBC, psql, sqlplus, nástroje typu DBeaver, databázový konektor či driver, MCP DB nástroje, DB shelly v Dockeru, CLI, skripty a ad-hoc dotazy, včetně ověřování dat, ladění a kontroly filtrů exportu/výpisů proti živé nebo lokální DB.

## Tvrdé pravidlo

Kdykoli dostaneš přístup k DB napřímo a můžeš s ní komunikovat, prováděj **pouze SELECT** dotazy bez vedlejších účinků. Nikdy nedělej `UPDATE`, `INSERT` a podobně. Pravidlo platí globálně napříč projekty i prostředími, **včetně vývojových a testovacích databází**.

## Povoleno

- `SELECT` (včetně joinů, poddotazů a CTE, které jen čtou)
- Read-only metadata (`EXPLAIN` bez mutace, `SHOW`, `\d`, `DESC`, kde jsou dostupné, nebo čtecí metadata rozhraní nástroje)
- Transakce, která se nikdy necommituje a obsahuje jen čtení (raději žádnou transakci nepoužívej)

## Zakázáno

- `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `UPSERT`, `REPLACE` ani jiné změny dat
- DDL: `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`
- DCL / změna session, která mění data nebo oprávnění: `GRANT`, `REVOKE`, `SET ROLE` pro zápisové cesty
- `CALL` / uložené procedury / funkce, které mohou zapisovat; dávky
- `COPY … FROM`, hromadné načtení, import, migrace
- Úpravy buněk a ukládání změn v databázovém editoru
- Commit jakéhokoli zápisu, včetně „dočasných“ oprav v produkčních/vývojových datech

## SELECT nemusí být bezpečný jen podle prvního slova

Nepoužívej `SELECT INTO`, který vytváří tabulku, zapisující CTE, sekvence `nextval`, funkce s vedlejšími účinky ani zamykací `SELECT … FOR UPDATE`.

Před spuštěním zkontroluj celý příkaz nebo skript. U neznámé funkce nejprve ověř, že nemění stav; při nejistotě dotaz nespouštěj.

## Rollback není ochrana

Nespoléhej na následný `ROLLBACK`. Ani dočasný zápis nebo zápis určený k vrácení není povolen.

## Když se zápis zdá potřebný

Zastav se a nespouštěj ho. Obecné zadání opravit chybu, ověřit export nebo připravit testovací data toto pravidlo neruší. Potřebná data vyhledej pomocí `SELECT`. Řekni uživateli, jaká změna by byla potřeba, a počkej na výslovný pokyn v aktuálním turnu. I tehdy nech změnu stavu na uživateli (nebo na vyhrazené migraci či výslovně zadaném uživatelském scénáři aplikace) místo ad-hoc zápisů agenta; zákaz neobcházej jiným kanálem.

Toto pravidlo omezuje **provádění** operací proti připojené databázi. Nebrání čtení a úpravám zdrojového kódu ani přípravě SQL souboru k revizi, ale neopravňuje takový soubor proti DB spustit.

---
Zdroj: sjednoceno z `.cursor\skills\db-readonly-select-only\SKILL.md` a `.codex\skills\database-select-only\SKILL.md` (pracovní Dell, 2026-12-10). Stejné téma; Codex je podrobnější (SELECT INTO, nextval, FOR UPDATE, rollback, zákaz obejití jiným kanálem) – převzato vše.
