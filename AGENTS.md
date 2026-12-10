# AGENTS.md

Tento repozitář je centrální knihovna instrukcí pro AI agenty Romana Duška. Platí pro všechny nástroje (Cursor, Codex, Grok Bot a další) a pro všechny jeho stroje.

Postup načtení:

1. Vždy si přečti `preferences/`. Obsahuje obecná pravidla, např. volbu nejmenšího diffu nebo odhad počtu řádků kódu.
2. Pokud běžíš jako subagent, přečti složku své role v `subagents/` (`analyst`, `implementer`, `tester`).
3. Prompty a tipy v `prompts/` (např. edge-case review) použij, když se hodí k úkolu.

Pokud se instrukce v podsložce liší od tohoto souboru, má přednost konkrétnější instrukce.
