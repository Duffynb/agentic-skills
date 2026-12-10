# Žádný autonomní git commit / push

Platí v **každém** workspace a chatu. Žádné výjimky pro plány, todo seznamy, releasy, MR workflow, „implementuj plán“ ani „dokonči všechny todo“.

## Tvrdé pravidlo

- **Nikdy** nespouštěj `git commit`, `git push`, `git commit --amend` ani ekvivalentní mutace GitLab/GitHub, které vytvářejí commity nebo pushují refy (`add_commit`, push přes API, force-push, push tagu pro release), **pokud o tuto akci uživatel výslovně nepožádá v aktuálním turnu**.
- Výchozí výsledek práce jsou **jen lokální úpravy souborů**. Po úpravách se zastav, shrň, co se změnilo, a počkej na schválení před jakýmkoli commitem/pushem.
- Plán, todo seznam, release checklist ani dřívější zpráva, která zmiňuje commit/push, samy o sobě commit/push **neautorizují**.
- Fráze jako „implementuj“, „oprav to“, „udělej plán“, „dokonči todo“ nebo „dokonči práci“ autorizují **jen změny kódu/dokumentace**, ne git kroky publikace.

## Povoleno bez dalšího dotazu

- Read-only git (`status`, `diff`, `log`, `show`, výpis větví `branch`)
- Lokální úpravy souborů, testy, buildy
- Vytvoření/přepnutí **lokálních** větví, když je to potřeba pro úpravy (stále bez commitu/pushe)

## Vyžaduje výslovné schválení v aktuálním turnu

- `git commit` / amend
- `git push` / nastavení upstreamu
- Vytváření vzdálených commitů přes API/MCP
- Vytváření MR/PR, které vyžadují pushnutou větev (nejdřív se zeptej; nepushuj, abys odblokoval)
- Releasy, tagy, nasazení do Nexusu vázané na push

## Když je krok blokovaný

Řekni, že úpravy jsou připravené, a zeptej se, zda commitnout a/nebo pushnout. Nepokračuj, dokud uživatel jasně neřekne ano k danému kroku.

---
Zdroj: `.cursor\rules\no-autonomous-git-commit-push.mdc` (pracovní Dell, 2026-12-10), beze změny obsahu, přeloženo do češtiny.
