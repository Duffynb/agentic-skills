# agentic-skills

Centrální knihovna instrukcí pro AI agenty (Cursor, Codex, Grok Bot a další), které Roman používá napříč svými stroji. Na jednom místě drží obecné preference, instrukce pro subagenty a osvědčené prompty, aby se všichni agenti chovali stejně.

Obsah vznikl sjednocením globálních pravidel, subagentů a skills z Cursoru (`.cursor`) a Codexu (`.codex`) na pracovním notebooku (Dell Latitude 5411), stav k 10. 12. 2026.

## Struktura

- `AGENTS.md` – vstupní bod pro agenty, krátký úvod, seznam souborů a pořadí načtení.
- `preferences/` – obecná pravidla, která platí vždy:
  - `propose-change-with-size.md` – návrh změny vždy s plánovaným diffem a odhadem rozsahu; počet řádků celkem a zvlášť jen živý kód,
  - `eslint-no-undefined.md` – v JS/TS nepoužívat identifikátor `undefined`, ověření lintu včetně testů,
  - `db-readonly-select-only.md` – přímý přístup k databázi jen pro čtení (SELECT),
  - `no-autonomous-git-commit-push.md` – žádný commit ani push bez výslovného souhlasu v aktuálním turnu,
  - `spring-circular-reference.md` – kontrola kruhových závislostí Spring beanů; `@Lazy` jen jako poslední možnost s odůvodněním,
  - `module-prefixed-logging.md` – logovací zprávy začínají zkratkou modulu (`MODUL: zpráva`),
  - `pipeline.md` – pipeline analyst → OK → implementer → reviewer → OK → tester,
  - `ai-golem-workflow.md` – příjem issue/MR z firemního GitLabu DERS (jen pro firemní projekty DERS).
- `subagents/` – instrukce pro jednotlivé role subagentů, každá v souboru `AGENTS.md`:
  - `analyst/` – read-only analýza zadání a plán před kódováním,
  - `implementer/` – implementace schváleného plánu,
  - `reviewer/` – nezávislé code review bez oprav,
  - `tester/` – testování a ověření, jen smysluplné testy.
- `prompts/` – tipy a šablony promptů, např. revize okrajových případů (edge-case review). Zatím prázdné (jen zástupný README).

## Jak agenti instrukce načítají

1. Agent začíná souborem `AGENTS.md` v kořeni repozitáře. Cursor i Codex ho umí načíst automaticky, když je repozitář otevřený nebo naklonovaný v pracovním adresáři.
2. Z `AGENTS.md` pokračuje do `preferences/`, které platí vždy.
3. Podle role, ve které běží, načte `subagents/<role>/AGENTS.md`.
4. Prompty z `prompts/` používá podle potřeby, nebo když na ně odkazuje zadání.

Pokud se instrukce liší, má přednost konkrétnější instrukce: instrukce konkrétního projektu před tímto repozitářem, role v `subagents/<role>` před `preferences/` a `preferences/` před kořenovým `AGENTS.md`.

Jiný projekt může tyto instrukce převzít tak, že repozitář naklonuje (nebo přidá jako submodul) a ve svém `AGENTS.md` na něj odkáže.
