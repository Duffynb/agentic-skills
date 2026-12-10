# Spring: kontrola kruhových závislostí beanů

Použij před dokončením změn kódu, které zasahují do dependency injection, zapojení služeb, importů modulů nebo inicializace – zejména při přidání nebo změně `@Autowired`, `@Inject`, constructor injection nebo závislostí mezi managery/službami ve Spring/Java backendech (EOC, SimplifyWorks, start v Dockeru/Mavenu) – a při diagnostice chyb startu kvůli kruhové závislosti.

## Tvrdé pravidlo

Před dokončením každé změny Spring backendu ověř, že nevznikla nová kruhová závislost beanů. Pravidlo platí napříč projekty. U ostatních změn kódu nejprve posuď, zda zasahují do dependency injection, importů nebo inicializace; pokud ano, proveď odpovídající kontrolu cyklů daného runtime.

Typická chyba:

```text
Caused by: org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name 'eocLecturerContractUsageOverviewManagerImpl': Unsatisfied dependency expressed through field 'eocLecturerContractManager'; nested exception is org.springframework.beans.factory.BeanCurrentlyInCreationException: Error creating bean with name 'eocLecturerContractManagerImpl': Requested bean is currently in creation: Is there an unresolvable circular reference?
```

Hledej zejména `BeanCurrentlyInCreationException`, `UnsatisfiedDependencyException`, `Requested bean is currently in creation` a `unresolvable circular reference`. `UnsatisfiedDependencyException` může mít i jinou příčinu; vždy přečti celý řetězec příčin.

## Kdy kontrolu provést

Před dokončením jakékoli změny, která:

- přidává/mění `@Autowired` / `@Inject` / constructor injection mezi Spring beany,
- zapojuje managery/služby navzájem (A závisí na B, B už může záviset na A),
- se dotýká dvojic typu `*ManagerImpl` ↔ `*ManagerImpl` ve stejném modulu,
- mění `@Bean`, továrny nebo konfigurační třídy.

## Povinné ověření

1. Vypiš nové nebo změněné závislosti beanů v diffu: konstruktor, `@Autowired`, `@Inject`, `@Bean`, továrny a konfigurační třídy. U každé nové hrany `A → B` zkontroluj, zda `B` už přímo nebo nepřímo nezávisí na `A`. Zahrň rozhraní, skutečné implementace a zděděné injektované závislosti. Hledej cykly `A → B → A` i delší (`A → B → C → A`).
2. Pokud se mění zapojení Spring beanů, spusť existující startup/context test nebo přidej úzký regresní test s reálnými dotčenými beany a zakázanými kruhovými referencemi (`allowCircularReferences=false`). Mocky použij jen pro závislosti mimo prověřovaný řetězec. Mock nahrazující některý bean uvnitř cyklu chybu skryje. Kde je to praktické, ověř start aplikace nebo stejný běh Docker/Maven, který dříve ukázal stacktrace.
3. U opravy nejprve prokaž, že stejný test na původním zapojení selže kvůli kruhové závislosti, a poté že s opravou projde. Ověř také relevantní funkční testy.
4. Při dokončení uveď provedený test zapojení a výsledek. Pokud prostředí skutečné spuštění neumožňuje, výslovně uveď, že startup nebyl ověřen (jen statická kontrola cyklů); úspěšný build ani unit testy s mocky nejsou důkazem funkčního zapojení.

## Oprava

Odstraň příčinu cyklu v odpovídající existující vrstvě podle **nejbližšího místního vzoru modulu** (nevymýšlej novou architekturu). Typické místní možnosti:

- přerušit závislost (přesunout sdílenou logiku, volat druhou stranu přes existujícího collaboratora vyšší úrovně),
- injektovat užšího collaboratora / už používaného helpera místo celého partnerského manageru.

Příklad: pokud správce smluv začne používat přehled čerpání, který již používá správce smluv, ponech koordinaci v existujícím volajícím a přípravu čerpání ve správci čerpání. Nevkládej obchodní výpočty do controlleru.

**`@Lazy` (rozhodnuto podle přísnějšího pravidla Codexu):** nejdřív refaktoring, který odstraní příčinu cyklu. `@Lazy`, `ObjectProvider`, ruční `getBean()` ani `spring.main.allow-circular-references=true` nepoužívej jako výchozí opravu – tyto prostředky mohou problém pouze odložit nebo zakrýt. `@Lazy` je přípustný **jen jako poslední možnost**, a to s písemným odůvodněním, proč refaktoring v existující vrstvě není vhodný.

Zachovej malé změny a místní architekturu; nevytvářej novou vrstvu jen kvůli obcházení cyklu. Upřednostni nevkládat novou vzájemnou závislost managerů, když už existuje jeden směr.

Zelené unit testy, úspěšná kompilace ani domněnka, že field injection cyklus dovolí, nenahrazují uvedené ověření.

## Kritéria hotovo

- Žádný nový vzájemný cyklus injekcí ve změněných beanech.
- Uvedený test zapojení a jeho výsledek; pokud startup neběžel, výslovně uvedené zbývající riziko.
- Pokud byl použit `@Lazy` jako poslední možnost, je u něj písemné odůvodnění.

---
Zdroj: sjednoceno z `.cursor\skills\spring-circular-reference\SKILL.md` a `.codex\skills\spring-circular-reference-check\SKILL.md` (pracovní Dell, 2026-12-10).
Rozpor `@Lazy`: Cursor ho připouštěl, „jen pokud tento vzor už poblíž existuje“; Codex ho jako výchozí opravu nedoporučuje. Podle Romanova rozhodnutí použito přísnější pravidlo Codexu (nejdřív refaktoring, `@Lazy` jen jako poslední možnost s odůvodněním).
