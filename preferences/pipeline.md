# Pipeline (analyst → implementer → reviewer → tester)

Platí pro všechny projekty. Spouští se jen na povel uživatele.

Použij, kdykoli uživatel řekne něco jako „udělej pomocí pipeline“, „pomocí pipeline“, „spusť pipeline“, „pipeline“ nebo jinak požádá o práci přes tuto pipeline.

Kdykoli zazní povel ve smyslu **"udělej pomocí pipeline"**, myslí se tím tato pipeline:

1. **analyst** (read-only, `subagents/analyst/AGENTS.md`) → zastav a čekej na mé OK
2. po OK: **implementer** (`subagents/implementer/AGENTS.md`)
3. **reviewer** (bez oprav, `subagents/reviewer/AGENTS.md`) → zastav a čekej na mé OK; uživatel rozhodne, zda se nejdřív refaktoruje nebo opraví nálezy (případně se znovu spustí implementer a reviewer)
4. po OK: **tester** (`subagents/tester/AGENTS.md`)

## Pravidla běhu

- Použij subagenty `analyst` → `implementer` → `reviewer` → `tester` v tomto pořadí.
- Po kroku 1 **vždy zastav**. Nespouštěj implementer, dokud uživatel v aktuálním turnu výslovně neřekne OK (nebo ekvivalent schválení).
- **Reviewer** jen hlásí findings – **žádné opravy**, žádné edity.
- Po kroku 3 (reviewer) **vždy zastav** a předlož uživateli nálezy review. Nespouštěj tester, dokud uživatel v aktuálním turnu výslovně neřekne OK (nebo ekvivalent schválení). Uživatel rozhodne, zda se nejdřív bude refaktorovat nebo opravovat nálezy; pokud ano, znovu spusť implementer a poté reviewer a znovu zastav kvůli OK. Testy se píší až tehdy, když je implementace po review odsouhlasená.
- **Tester** ověřuje (testy / checklist); neimplementuje novou funkcionalitu mimo nutné opravy test harness, pokud uživatel neřekne jinak.
- Mezi kroky stručně shrň výsledek fáze; po celém běhu shrň verdikty a zeptej se na commit/push jen pokud platí globální git pravidla.
- Commit/push pipeline sama o sobě **neautorizuje** – stále vyžaduj explicitní souhlas v aktuálním turnu (viz `no-autonomous-git-commit-push.md`).

---
Zdroj: `.cursor\skills\ders-pipeline\SKILL.md` (pracovní Dell, 2026-12-10). Obsah byl oproti originálu změněn: přidáno druhé zastavení po reviewerovi (před testerem) a pipeline je zobecněná na všechny projekty (soubor přejmenován na `pipeline.md`).
