# agentic-skills

Centrální knihovna instrukcí pro AI agenty (Cursor, Codex, Grok Bot a další), které Roman používá napříč svými stroji. Na jednom místě drží obecné preference, instrukce pro subagenty a osvědčené prompty, aby se všichni agenti chovali stejně.

## Struktura

- `AGENTS.md` – vstupní bod pro agenty, krátký úvod a odkazy na ostatní složky.
- `preferences/` – obecné preference, např. volba nejmenšího možného diffu nebo odhady počtu řádků kódu.
- `subagents/` – instrukce pro jednotlivé role subagentů:
  - `analyst/` – analýza zadání a kódu,
  - `implementer/` – samotná implementace,
  - `tester/` – testování a ověření.
- `prompts/` – tipy a šablony promptů, např. revize okrajových případů (edge-case review).

## Jak agenti instrukce načítají

1. Agent začíná souborem `AGENTS.md` v kořeni repozitáře. Cursor i Codex ho umí načíst automaticky, když je repozitář otevřený nebo naklonovaný v pracovním adresáři.
2. Z `AGENTS.md` pokračuje do `preferences/`, které platí vždy.
3. Podle role, ve které běží, načte odpovídající složku v `subagents/`.
4. Prompty z `prompts/` používá podle potřeby, nebo když na ně odkazuje zadání.

Jiný projekt může tyto instrukce převzít tak, že repozitář naklonuje (nebo přidá jako submodul) a ve svém `AGENTS.md` na něj odkáže.
