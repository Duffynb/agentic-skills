# Prefix logovacích zpráv podle modulu

Použij při přidávání, úpravě nebo review aplikačních logovacích příkazů v jakémkoli modulu nebo projektu.

Každá aplikační logovací zpráva musí začínat zkratkou aktuálního modulu následovanou dvojtečkou a mezerou: `MODUL: zpráva`.

- Pravidlo platí globálně napříč projekty a pro všechny úrovně logování.
- Zkratku určuj podle aktuálního modulu, jeho instrukcí a zavedených prefixů. Pro modul EOC používej `EOC: `; v jiném modulu použij jeho vlastní zkratku.
- Prefix vlož přímo na začátek textu zprávy v loggeru. Název loggeru, třídy ani prefix doplněný logovacím formátovačem jej nenahrazuje.
- Zachovej parametry zprávy, předání výjimky a místní pravidla pro logování.
- Před dokončením zkontroluj prefix u všech nových nebo upravených logovacích zpráv v diffu.

Příklad pro EOC:

```java
LOG.info("EOC: Rozesilani pripominek neaktivnich smluv u rozvrhu zahajeno");
```

---
Zdroj: `.codex\skills\module-prefixed-logging\SKILL.md` (pracovní Dell, 2026-12-10), beze změny obsahu. V Cursoru obdoba není.
