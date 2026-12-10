# Návrh změny s diffem a odhadem rozsahu

Platí globálně pro všechny projekty a chaty, kdykoli agent **navrhuje** úpravu kódu nebo dokumentace (oprava, funkce, refaktoring, plán) nebo odpovídá, jak by se změna udělala, aniž by ji zatím provedl.

## Pravidlo

Každý plán nebo návrh úprav musí obsahovat **plánovaný diff** a odhad rozsahu: kolik cca souborů se změní a kolik řádků se změní. Jasně označ, že jde o **odhad před implementací**.

- Počet souborů stačí souhrnně: nové, upravené a odstraněné.
- Počet řádků uváděj vždy dvakrát, odděleně: **celý diff** (`+ / −`, včetně testů, dokumentace a dalších souborů) a zvlášť **pouze řádky živého kódu**.

## Živý kód

Živý kód = produkční zdroj, který běží v aplikaci (manager, service, controller, frontend, SQL a migrace, konfigurace v `src/main` a obdobné).

Do živého kódu nepočítej testy, dokumentaci, příručky, snapshoty a ostatní neprodukční soubory.

## Povinný výstup při návrhu změny

Před žádostí o implementaci (nebo když jen navrhuješ) uveď:

1. **Rozsah** – přibližný počet souborů (nové / upravené / odstraněné jako souhrnný počet). Přibližné řádky přidané/odebrané v celém diffu a zvlášť počet řádků jen živého kódu.
2. **Diff** – konkrétní unified diff nebo ekvivalentní hunks před/po pro zamýšlenou úpravu. Použij skutečné cílové cesty a minimální hunks; žádné vágní „nějak změnit X“.

## Formát

````markdown
**Rozsah (odhad před implementací):**
- upraveno N souborů (případně + nové / − odstraněné)
- cca +A / −B řádků celkem
- z toho pouze +C / −D řádků živého kódu

```diff
--- a/path/File.java
+++ b/path/File.java
@@
- old
+ new
```
````

Příklad: změní se 1 řádek v manageru, 50 řádků v testech a 50 řádků v dokumentaci:

- upraveno 3 soubory
- upraveno cca 100 řádků
- z toho pouze 1 řádek živého kódu

## Poznámky

- Před úpravou mohou být počty přibližné; po skutečném diffu je případně zpřesni.
- Počet souborů zůstává souhrnný. Rozdělení se týká jen řádků.
- Počet řádků živého kódu uveď vždy, i když se rovná celkovému počtu nebo je nulový.
- U návrhů přes více souborů ukaž důležité hunks; ostatní soubory uveď v řádku rozsahu, pokud jsou jejich diffy mechanické.
- Blok s diffem a rozsahem nevynechávej ani tehdy, když je návrh „úzký“ nebo „na jeden řádek“.

---
Zdroj: sjednoceno z `.codex\AGENTS.md` a `.cursor\skills\propose-change-with-size\SKILL.md` (pracovní Dell, 2026-12-10). Stejné pravidlo; Cursor varianta navíc vyžaduje ukázku diffu a formát výstupu – převzato.
