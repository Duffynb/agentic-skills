# subagents

Instrukce pro role subagentů. Každá role má ve své složce soubor `AGENTS.md` se sjednocenou definicí role (z `.cursor\agents\*.md` a `.codex\agents\*.toml`).

- `analyst/` – read-only analýza zadání a plán před kódováním,
- `implementer/` – implementace schváleného plánu,
- `reviewer/` – nezávislé code review bez oprav,
- `tester/` – testování a ověření, jen smysluplné testy.

Pořadí při práci „pomocí pipeline“ popisuje `preferences/pipeline.md`.
