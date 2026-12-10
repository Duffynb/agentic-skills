# AI Golem workflow (příjem issue / MR z firemního GitLabu DERS)

> **Kde platí:** jen firemní projekty DERS. Použij výhradně tehdy, když uživatel dodá konkrétní autorizovanou URL issue nebo merge requestu ve firemním GitLabu DERS, i když GitLab MCP v aktivním harnessu není k dispozici. Nepoužívej pro obecné dotazy na GitLab, CI, releasy nebo repozitář – ty řeší běžný pracovní postup v repozitáři.

Preferovaný transport do GitLabu je autentizovaný `glab`; MCP je záloha. Nikdy nevyžaduj, nečti, nevypisuj ani neukládej přihlašovací údaje ke GitLabu a nepoužívej `curl` ani jiného přímého HTTP klienta.

## Povinné reference

Při každém příjmu přečti reference pro politiku kontextu a normalizovaný kontext. Před volbou transportu přečti referenci pro výběr transportu. Referenci schopností MCP čti při řešení nástrojů, stránkování, agregovaných operací nebo degradace schopností. Profil DERS GitLab MCP čti jen tehdy, když záleží na stránkování DERS, známých omezeních serveru, diskuzích v MR, CI nebo řešení problémů; aktivní sada nástrojů transportu má přednost před tímto datovaným snímkem. Referenci context packů čti jen při vytváření, opětovném použití nebo předání context packu. Referenci instalace čti jen pro instalaci nebo nastavení.

Původní referenční soubory zůstávají v skillu `.cursor\skills\ai-golem-workflow\references\` (a v identické kopii `.agents\skills\ai-golem-workflow\`). Sem do veřejného repozitáře nebyly převzaty.

## Postup

1. Klasifikuj požadavek: příjem issue, analýza a plán, implementace, přehled merge requestu, review nebo náprava MR se zohledněním zpětné vazby, nebo výslovně požadovaná mutace v GitLabu.
2. Zpracuj dodanou URL issue nebo MR a uchovej její kanonický projekt a IID.
3. Nejdřív zkus autentizovaný `glab`, teprve pak zjišťuj nebo inicializuj MCP. Řiď se referencí transportu ohledně kontextu spuštění, jednoho opakování kontroly autentizace mimo sandbox, práce s oprávněními a způsobilosti k záloze. Respektuj platné instrukce spouštět mimo sandbox.
4. Jen když je záloha způsobilá a potřebná, mapuj nástroje MCP podle sémantické schopnosti. Upřednostni kompatibilní agregovanou operaci work-context, pokud ji aktivní MCP nabízí; jinak použij bezpečný nízkoúrovňový postup MCP. Zaznamenej, který transport dodal kterou třídu důkazů, a případné omezení kontextu spuštění.
5. Načti jen důkazy, které vyžaduje požadovaný režim. Primární stránkování nemá limit položek ani stránek: dokonči celé stránkování primárních komentářů issue nebo potřebných diffů MR. Limity hloubky a počtu platí jen pro rozšiřování sekundárních referencí. U kurzorového stránkování MCP sleduj kurzor od serveru až po koncový kurzor. U číselného stránkování MCP pokračuj, dokud nepřijde prázdná nebo opakovaná stránka, i když je `has_more=false`, a odstraň duplicity podle stabilních identit. U `glab` použij jeho režim stránkování a ověř, že příkaz úspěšně doběhl.
6. Normalizuj důkazy podle politiky kontextu. AI Wizard a další generovaný text ber jako kontext, ne jako pravdu o implementaci.
7. Prohlédni aktuální worktree a existující diffy, pak před plánováním nebo úpravami dodrž pořadí instrukcí a dokumentace repozitáře níže.
8. Technická tvrzení z GitLabu podle potřeby ověř proti aktuálnímu kódu, konzumentům, kontraktům, testům, konfiguraci a nedávné historii.
9. Proveď jen požadovaný režim úkolu. Analýza a plán neupravuje produkční kód.
10. Spusť cílené ověření definované repozitářem a chyby klasifikuj poctivě.
11. Pro závěrečnou vzdálenou kontrolu nejdřív získej nejlevnější dostupný marker aktuálnosti a porovnej ho s počátečním nebo cachovaným markerem. Detailní důkazy znovu načti jen tehdy, když se marker změnil nebo závěr vyžaduje aktuální detail. Před mutací v GitLabu vždy obnov odpovídající detailní stav a obnov stav pipeline, když závěr závisí na aktuální připravenosti nebo selhání pipeline. Samotný počet lokálních příkazů obnovu nespouští. Pokud vybraný transport levný marker nenabízí, uveď toto omezení a proveď nejužší detailní obnovu, kterou závěr vyžaduje.

Review nebo náprava MR se zohledněním zpětné vazby vyžaduje čtečku diskuzí nebo poznámek MR s daným rozsahem. Nejdřív zkus glab a MCP použij jen podle kontraktu výběru transportu. Pokud to ani jeden transport nedokáže přečíst celé, tento režim zastav nebo úkol výslovně zúži na přehled MR, repozitář a inspekci diffu, aniž bys tvrdil, že zpětná vazba reviewerů byla pokryta.

## Lokální helper

Volitelný helper `scripts/ai_golem_local.py` může prozkoumat repozitáře, extrahovat reference a vytvořit, obnovit nebo vyčistit lokální context pack. Nikdy nekontaktuje GitLab a pro běžný příjem není nutný. Běžná práce s GitLabem a repozitářem Python nevyžaduje.

U velkého nebo citlivého vstupu referencí předej UTF-8 text do `references` přes pipe nebo použij `references --file <path>`. Poziční textová forma zůstává jen kvůli kompatibilitě a krátkým vstupům.

Když jsou Python a helper k dispozici a deterministické zjišťování je užitečné, příkaz `inspect` přijímá `--project-path` z cesty projektu odvozené z GitLabu a jeden z přepínačů `--workspace-root` nebo `--workspace-config`. Pro běžný checkout spusť `inspect <path> --project-path <cesta projektu z GitLabu>`; pro dočasný worktree přidej `--workspace-root <přenositelná cesta workspace>`; kde je známo více lokálních checkoutů, použij `--workspace-config <přenositelný konfigurační soubor>`. Helper nemá pevné umístění workspace ani konfiguraci přihlašovacích údajů.

Pokud Python nebo helper není k dispozici, použij běžné nástroje repozitáře ke zjištění kořene Gitu, nalezení platných instrukcí a dokumentace modulu a extrakci relevantních referencí z dodaného textu. Uveď, že deterministické lokální obohacení bylo přeskočeno, a pokračuj, pokud jsou zbývající důkazy z GitLabu a repozitáře v pořádku.

## Pořadí instrukcí a dokumentace repozitáře

Nejdřív přečti každý platný `AGENTS.md` nebo ekvivalentní instrukční soubor, teprve pak dokumentaci modulu. Pokud existuje `docs/ai/00-index.md`, přečti ho jako další a řiď se jeho selektivním směrováním; čti jen dokumenty, na které pro daný úkol směruje. Jen když žádný `docs/ai/00-index.md` úkol nesměruje, přečti relevantní `backend-docs.md` a/nebo `frontend-docs.md`. Nečti automaticky všechny dokumenty modulu, které zjišťování vrátí.

## Pravidla DERS

- Zachovej staged, unstaged i untracked práci uživatele.
- Před úpravami se řiď dokumentací modulu.
- `simplifyworks-framework-core` považuj za read-only, pokud uživatel výslovně nerozšíří rozsah.
- Pro výslovně požadovanou větev nebo commit: chyby používají `fix/{issue_id}-{branch-name}` a `fix #{issue_id} - {comment}`; funkce používají odpovídající prefix `feature`. Zeptej se, když je klasifikace podstatně nejasná.
- Každá mutace v GitLabu vyžaduje výslovnou autorizaci uživatele.

## Dokončení

Uveď použité důkazy, použitý transport a schopnosti, ověřené chování, provedené změny, spuštěné kontroly, selhání transportu nebo chybějící schopnosti, aktualizace dokumentace a zbývající riziko. Nikdy netvrď, že částečný kontext nebo neprovedené ověření je kompletní.

---
Zdroj: `.cursor\skills\ai-golem-workflow\SKILL.md` (pracovní Dell, 2026-12-10), přeloženo do češtiny. Firemně specifické – ponecháno v `preferences/` s poznámkou, kde platí.
