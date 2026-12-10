# ESLint `no-undefined` a ověření lintu JS/TS

Použij při psaní, úpravě nebo review JavaScriptu/TypeScriptu (včetně JSX/TSX) a testů (včetně Jest fixtures), při opravě chyby ESLint `no-undefined`, při porovnávání s `undefined`, volitelných argumentech nebo wrapperech kolem `appendChild`/`insertBefore`.

ESLint pravidlo **`no-undefined`** je často zapnuté ve frontendech DERS / SimplifyWorks: identifikátor `undefined` se v kódu nesmí objevit.

## Tvrdé pravidlo

- **Nepiš** `undefined` jako hodnotu ani v porovnáních (`=== undefined`, `= undefined`, `void undefined` apod.).
- Povoleno: `typeof x === 'undefined'` (řetězec `'undefined'`, ne identifikátor).
- Místo kontrol volitelného argumentu přes `=== undefined` upřednostni `null`, chybějící argumenty, `arguments.length`, samostatné přetížení/wrappery funkcí nebo explicitní sentinelové hodnoty.
- Oprav to před dokončením úpravy.

## Preferované vzory

```js
// BAD
return referenceNode === undefined ? fn(child) : fn(child, referenceNode);
if (value === undefined) { ... }
let x = undefined;

// GOOD — separate wrappers
function wrapAppend(original) {
	return function (child) {
		return original.call(this, child);
	};
}
function wrapInsertBefore(original) {
	return function (child, referenceNode) {
		return original.call(this, child, referenceNode);
	};
}

// GOOD — typeof
if (typeof value === 'undefined') { ... }

// GOOD — null sentinel
let x = null;
```

## Ověření lintu

Změněné testovací soubory zahrň do ověření lintu. Úspěšné Jest testy nedokazují, že ESLint prochází.

1. Urči vlastnící balíček, jeho lint skript a efektivní konfiguraci ESLintu včetně importované sdílené konfigurace. Použij nainstalované nástroje projektu z pracovního adresáře daného balíčku.
2. Před hlášením dokončení spusť ESLint na všech změněných JS/TS souborech včetně nových souborů a testů. U opravy lintu nejdřív reprodukuj hlášenou chybu. Po opravě spusť zvlášť relevantní testy.
3. Výsledky lintu a testů uveď odděleně. Pokud kontrolu nelze spustit, uveď toto omezení místo tvrzení, že prošla. Ověření drž v rozsahu změny, pokud chyby nevyžadují jeho rozšíření.

## Hodnota undefined ve fixtures

Když efektivní konfigurace zapíná `no-undefined`, vyhni se identifikátoru `undefined` i v testovacích datech, nejen v aplikačním kódu.

- Zachovej přesnou sémantiku vstupu. `null`, chybějící vlastnost a vlastnost s hodnotou undefined nejsou zaměnitelné.
- Pokud to `no-void` dovoluje, použij `void 0`, když fixture potřebuje explicitně hodnotu undefined.
- Pokud `no-void` tento výraz zakazuje, použij vynechaný argument nebo přístup k chybějící vlastnosti jen tam, kde to zachová testovaný scénář.
- Nech lint pravidlo zapnuté. Kvůli fixture nepřidávej potlačení (suppression) ani neměň sdílenou konfiguraci.

Příklad, jen když to efektivní konfigurace dovoluje:

```js
test.each([[void 0, 100], [20, 80]])('discount=%s', (discount, expected) => {
    expect(calculatePrice(100, discount)).toBe(expected);
});
```

## Před dokončením úprav JS/TS

Prohledej nový/změněný kód na identifikátor `undefined` (kromě `typeof … 'undefined'`) a spusť lint podle postupu výše. Oprav před tím, než ohlásíš hotovo.

---
Zdroj: sjednoceno z `.cursor\rules\eslint-no-undefined.mdc`, `.cursor\skills\eslint-no-undefined\SKILL.md` a `.codex\skills\javascript-lint-verification\SKILL.md` (pracovní Dell, 2026-12-10). Codex doplňuje spouštění lintu a fixtures (`void 0`).
