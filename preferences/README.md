# preferences

Obecná pravidla pro všechny agenty. Každé pravidlo je v samostatném souboru `.md`. Platí **vždy**, pokud specifičtější instrukce (např. `AGENTS.md` konkrétního projektu) neříká jinak.

| Soubor | Obsah | Původ (pracovní Dell) |
|---|---|---|
| `propose-change-with-size.md` | Návrh změny vždy s plánovaným diffem a odhadem rozsahu; řádky celkem a zvlášť jen živý kód | Codex `AGENTS.md` + Cursor skill `propose-change-with-size` |
| `eslint-no-undefined.md` | Nepoužívat identifikátor `undefined` v JS/TS, ověření lintu včetně testů, `void 0` ve fixtures | Cursor rule + skill `eslint-no-undefined` + Codex skill `javascript-lint-verification` |
| `db-readonly-select-only.md` | Přímý přístup k DB jen pro čtení (SELECT bez vedlejších účinků) | Cursor skill `db-readonly-select-only` + Codex skill `database-select-only` |
| `no-autonomous-git-commit-push.md` | Žádný commit ani push bez výslovného souhlasu v aktuálním turnu | Cursor rule `no-autonomous-git-commit-push` |
| `spring-circular-reference.md` | Kontrola kruhových závislostí Spring beanů; `@Lazy` jen jako poslední možnost s odůvodněním | Cursor skill `spring-circular-reference` + Codex skill `spring-circular-reference-check` |
| `module-prefixed-logging.md` | Logovací zprávy začínají zkratkou modulu (`MODUL: zpráva`) | Codex skill `module-prefixed-logging` |
| `pipeline.md` | Pipeline analyst → OK → implementer → reviewer → OK → tester (zastavení a čekání na OK po analystovi i po reviewerovi; jen na povel „pomocí pipeline“) | Původní Cursor pipeline skill (cesta ve zdrojové patičce souboru), upraveno: přidáno 2. zastavení, zobecněno |
| `ai-golem-workflow.md` | Příjem issue/MR z firemního GitLabu DERS (jen pro firemní projekty DERS) | Cursor skill `ai-golem-workflow` |
