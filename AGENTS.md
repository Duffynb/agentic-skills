# AGENTS.md

Tento repozitář je centrální knihovna instrukcí pro AI agenty Romana Duška. Platí pro všechny nástroje (Cursor, Codex, Grok Bot a další) a pro všechny jeho stroje.

Postup načtení:

1. Vždy si přečti `preferences/`. Obsahuje obecná pravidla:
   - `preferences/propose-change-with-size.md` – návrh změny s plánovaným diffem a odhadem rozsahu (celkem a jen živý kód),
   - `preferences/eslint-no-undefined.md` – ESLint `no-undefined` v JS/TS a ověření lintu,
   - `preferences/db-readonly-select-only.md` – přímý přístup k DB jen pro čtení (SELECT),
   - `preferences/no-autonomous-git-commit-push.md` – žádný commit ani push bez výslovného souhlasu v aktuálním turnu,
   - `preferences/spring-circular-reference.md` – kontrola kruhových závislostí Spring beanů,
   - `preferences/module-prefixed-logging.md` – prefix logovacích zpráv podle modulu,
   - `preferences/pipeline.md` – pipeline analyst → OK → implementer → reviewer → OK → tester (zastavení a čekání na OK po analystovi i po reviewerovi; jen na povel „pomocí pipeline“),
   - `preferences/ai-golem-workflow.md` – příjem issue/MR z firemního GitLabu DERS (jen pro firemní projekty DERS).
2. Pokud běžíš jako subagent, přečti soubor `AGENTS.md` ve složce své role v `subagents/`:
   - `subagents/analyst/AGENTS.md`,
   - `subagents/implementer/AGENTS.md`,
   - `subagents/reviewer/AGENTS.md`,
   - `subagents/tester/AGENTS.md`.
3. Prompty a tipy v `prompts/` (např. edge-case review) použij, když se hodí k úkolu.

Přednost instrukcí: má přednost konkrétnější instrukce. Instrukce konkrétního projektu (jeho `AGENTS.md`) má přednost před tímto repozitářem; v rámci tohoto repozitáře má role v `subagents/<role>` přednost před obecnými pravidly v `preferences/`, a ta mají přednost před tímto souborem.
