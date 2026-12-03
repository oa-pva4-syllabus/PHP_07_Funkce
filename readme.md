# PVA4 — PHP 07: Funkce

Obsahem repozitáře je cvičení k přednášce *Funkce*. Navazuje na
`PHP_05_Cykly_Pole` — pokračujete ve fiktivní aplikaci **Maturita**,
portálu pro maturitní témata a konzultace.

Aplikace funguje, ale výpočty jsou rozházené po stránkách: řetězec
podmínek pro pozdrav, skloňování slova „den“, převod známky na slovo,
počítání konzultací… Kdybyste stejný výpočet potřebovali na jiné stránce,
museli byste ho zkopírovat. Dnes ho přesunete do **funkcí** v jednom
souboru `includes/functions.php`. Stránky pak funkce jen zavolají a
výsledek vypíšou.

## Struktura projektu

```
/includes
  config.php        ← Než začnete, ÚKOL 1
  functions.php     ← sem patří všechny funkce (ÚKOL 2–8)
/templates
  header.php, footer.php, menu.php, metric-card.php   ← beze změny
index.php           ← Přehled: ÚKOL 1–5
aboutme.php         ← Profil: ÚKOL 1, 6–8
contact.php         ← Kontakt: ÚKOL 1
odpovedi.md         ← odpovědi na otázky z úkolů
```

## Jak postupovat

Zadání úkolů je níže v tomto README. V kódu najdete **značky**
`// --- ÚKOL N: … ---` (v PHP) a `<!-- ÚKOL N: … -->` (v HTML), které
ukazují, kam řešení patří. Když kód přesunete do funkce, značku smažte.

| Úkol | Soubor | Co děláte |
| --- | --- | --- |
| 1 | všechny PHP soubory | `declare(strict_types=1);` a načtení souboru funkcí |
| 2 | `functions.php`, `index.php` | Pozdrav a tvar slova „den“ — první funkce |
| 3 | `functions.php`, `index.php` | Oprava špatně napsané funkce `printDeadline()` **[+ odpověď]** |
| 4 | `functions.php`, `index.php` | Známka slovně — `match` ve funkci |
| 5 | `functions.php`, `index.php` | Průměrná známka — pole jako parametr |
| 6 | `functions.php`, `aboutme.php` | Konzultace — výchozí hodnota parametru a návrat `null` |
| 7 | `functions.php`, `aboutme.php` | Plán psaní — cyklus ve funkci |
| 8 | `functions.php`, `aboutme.php` | **Bonus:** osnova práce — rekurze |
| 9 | `odpovedi.md` | Pokus se strict types **[odpověď]** |

Úkoly označené **[+ odpověď]** chtějí kromě kódu i krátkou odpověď do
souboru `odpovedi.md` pod nadpis daného úkolu.

**Názvy, parametry a typy funkcí dodržte přesně podle zadání** —
automatická kontrola funkce volá a porovnává, co vrátí.

## Pravidla pro funkce v tomto cvičení

- Každá funkce má **datový typ** u všech parametrů i u návratové hodnoty.
- Funkce výsledek **vrací** (`return`), nic nevypisuje (`echo`).
  Vypisuje až stránka: `<?php echo getGreeting($hour); ?>`.
- Funkce nepoužívá `global` — všechno, co potřebuje, dostane parametrem.
- `includes/functions.php` funkce jen **definuje**, nic nevypisuje
  a nic nevolá.

## Než začnete

V `includes/config.php` přepište `yourName` na své jméno a verzi
aplikace zvyšte na `1.4`.

## Zadání

### ÚKOL 1 · Strict types a soubor funkcí

1. Na začátek **každého** PHP souboru v kořeni a ve složce `includes/`
   (`index.php`, `aboutme.php`, `contact.php`, `includes/config.php`,
   `includes/functions.php`) napište hned za `<?php` jako první příkaz:

   ```php
   declare(strict_types=1);
   ```

2. `index.php` už soubor funkcí načítá. Do `aboutme.php` přidejte pod
   načtení konfigurace stejný řádek:

   ```php
   require_once __DIR__ . '/includes/functions.php';
   ```

   `require_once` načte soubor jen jednou — funkci se stejným názvem
   PHP podruhé definovat nedovolí.

### ÚKOL 2 · Pozdrav a tvar slova „den“ (`functions.php`, `index.php`)

V `index.php` jsou dva řetězce podmínek, které přesunete do funkcí:

| Funkce | Vrací |
| --- | --- |
| `getGreeting(int $hour): string` | `Dobré ráno`, `Dobrý den`, `Dobrý večer` nebo `Dobrou noc` podle hodiny — stejné hranice jako dosud |
| `getDaysWord(int $days): string` | `den`, `dny` nebo `dní` podle počtu; záporný počet se skloňuje stejně jako kladný (`-2` → `dny`) |

Místo přiřazení `$greeting = 'Dobré ráno';` napíšete ve funkci
`return 'Dobré ráno';` — `return` funkci zároveň ukončí, takže
`elseif` ani `else` už nepotřebujete.

V `index.php` pak řetězec podmínek nahraďte jedním řádkem:

```php
$greeting = getGreeting($hour);
```

**Očekávaný výstup:** `index.php?hour=7` → `Dobré ráno, …!`,
`index.php?hour=23` → `Dobrou noc, …!`.

### ÚKOL 3 · Oprava špatné funkce (`functions.php`, `index.php`) [+ odpověď]

V `includes/functions.php` je připravená funkce `printDeadline()`.
Funguje, ale je napsaná přesně tak, jak se funkce psát **nemají**:
data si bere přes `global` a výsledek rovnou vypisuje.

Nahraďte ji dvěma funkcemi — jedna funkce = jedna úloha:

| Funkce | Vrací |
| --- | --- |
| `getDeadlineText(int $daysLeft): string` | `Do odevzdání zbývá 12 dní.`, `Termín odevzdání je dnes!` nebo `Termín odevzdání uplynul o 1 den.` |
| `getDeadlineClass(int $daysLeft): string` | `text-green-600` (víc než 7 dní), `text-amber-600` (1–7 dní), jinak `text-red-600` |

Tvar slova „den“ si `getDeadlineText()` zjistí voláním vaší funkce
`getDaysWord()` — funkce může volat jinou funkci.

V `index.php` místo `<?php printDeadline(); ?>` vypište odstavec sami:

```php
<p class="mt-4 text-sm font-medium <?php echo getDeadlineClass($daysLeft); ?>"><?php echo getDeadlineText($daysLeft); ?></p>
```

Funkci `printDeadline()` pak smažte, stejně jako proměnné `$daysCount`
a `$daysWord` z `index.php` — už je nikdo nepotřebuje.

**Očekávaný výstup:** `index.php?days=3` → oranžové
`Do odevzdání zbývá 3 dny.`, `index.php?days=-1` → červené
`Termín odevzdání uplynul o 1 den.`

**Do `odpovedi.md`:** Napište dva důvody, proč byla `printDeadline()`
napsaná špatně.

### ÚKOL 4 · Známka slovně (`functions.php`, `index.php`)

Výraz `match`, který v tabulce převádí známku na slovo, přesuňte do
funkce `getGradeText(int $grade): string`. Funkce může vrátit výsledek
`match` rovnou: `return match ($grade) { … };`.

V tabulce pak vypište `<?php echo getGradeText($topic['grade']); ?>`
a proměnnou `$gradeText` z cyklu smažte.

**Očekávaný výstup:** tabulka beze změny — `1 (výborně)`, `3 (dobře)`…

### ÚKOL 5 · Průměrná známka (`functions.php`, `index.php`)

Napište funkci `calculateAverageGrade(array $topics): float`. Parametrem
dostane celé pole témat, cyklem sečte známky a vrátí průměr zaokrouhlený
na dvě desetinná místa (`round(…, 2)`).

Pozor na prázdné pole: dělit nulou nejde. Když pole nemá žádné téma,
funkce hned na začátku vrátí `0.0`.

V `index.php` pak `$averageGrade = calculateAverageGrade($topics);`
a ze statistik smažte `$gradeSum` — nejlepší a nejhorší známku dál
počítá cyklus na stránce.

**Očekávaný výstup:** karta `Průměrná známka` **2.25**.

### ÚKOL 6 · Konzultace (`functions.php`, `aboutme.php`)

Oba cykly nad `$consultations` přesuňte do funkcí:

| Funkce | Vrací |
| --- | --- |
| `countConsultations(array $consultations, string $state = 'done'): int` | počet konzultací v daném stavu; bez druhého argumentu počítá absolvované (`done`) |
| `findNextConsultation(array $consultations): ?string` | `datum – téma` první naplánované (`planned`) konzultace, a když žádná není, `null` |

`?string` znamená „řetězec, nebo `null`“. Ve funkci `findNextConsultation()`
nepotřebujete `break` — `return` uvnitř cyklu ukončí celou funkci.

Na stránce:

```php
$myConsultations = countConsultations($consultations);
$nextConsultation = findNextConsultation($consultations) ?? 'žádná není naplánovaná';
```

Operátor `??` dosadí text, když funkce vrátí `null`.

**Očekávaný výstup:** `Konzultace: 2 z 3`,
`Nejbližší konzultace: 5. 11. 2026 – Návrh databáze`. A navíc:
`countConsultations($consultations, 'planned')` vrátí `2`.

### ÚKOL 7 · Plán psaní (`functions.php`, `aboutme.php`)

Cyklus `while` z minula přesuňte do funkce
`calculateWeeks(int $pagesTotal, int $pagesPerWeek): int`, která vrátí
počet týdnů. Proměnná `$pagesWritten` bude jen uvnitř funkce.

Na stránce: `$weeksNeeded = calculateWeeks($pagesTotal, $pagesPerWeek);`

**Očekávaný výstup:** `Při 4 stranách týdně napíšete 30 stran za 8 týdnů.`
(a `calculateWeeks(0, 4)` vrátí `0`).

### ÚKOL 8 · Bonus: osnova práce (`functions.php`, `aboutme.php`)

V `aboutme.php` přibylo pole `$outline` — osnova maturitní práce. Každá
kapitola má klíč `chapters` s polem podkapitol a ty mohou mít další
podkapitoly. `count($outline)` spočítá jen hlavní kapitoly (4).

Napište funkci `countChapters(array $chapters): int`, která spočítá
**všechny** kapitoly ve všech úrovních. Hloubku vnoření dopředu neznáte,
proto použijte **rekurzi**: každá kapitola se počítá jako 1 + počet jejích
podkapitol — a ten spočítá zase `countChapters()`. Prázdné pole má 0 kapitol.

V kartě *Osnova práce* doplňte větu:

```
Osnova má 4 hlavní kapitoly, celkem 10 kapitol.
```

(Obě čísla vypisujte z funkcí.)

### ÚKOL 9 · Strict types v praxi [odpověď]

V `index.php` dočasně smažte `(int)` z řádku
`$hour = (int) ($_GET['hour'] ?? date('G'));` a otevřete
`index.php?hour=7`. Co se stane a proč? Odpověď napište do
`odpovedi.md` a `(int)` pak **vraťte zpět**.

## Jak spustit stránku

**Přes FlyEnv:** nastavte tuto složku jako document root webu a otevřete
`http://localhost/index.php` (port si ověřte v nastavení FlyEnv).

**Bez nastavování** — vestavěný server PHP, ve složce s cvičením spusťte:

```sh
php -S localhost:8000
```

…a otevřete `http://localhost:8000/index.php`. Parametry z minula
(`?hour=`, `?days=`, `aboutme.php?status=approved`) fungují dál.

## Konvence, které se od vás čekají

Stejné jako v předchozích cvičeních, navíc z přednášky o funkcích:

- **Název funkce** v camelCase, sloveso + předmět: `getGreeting`,
  `calculateWeeks`, `countChapters`.
- **Typy všude** a `declare(strict_types=1);` na začátku každého souboru.
- **`return`, ne `echo`** — o výpisu rozhoduje stránka.
- **Žádné `global`** — data funkce dostává parametrem.
- **Hodnoty z adresy** (`$_GET`) jsou vždy řetězce — před předáním funkci
  je převeďte `(int)`.

## Jak poznáte, že to máte správně

- Stránky vypadají **stejně jako na začátku** — měnili jste, kde se
  výpočty dělají, ne co se zobrazí.
- V `index.php` ani `aboutme.php` nezůstal řetězec podmínek, `match`
  ani `while` — všechno počítají funkce.
- Na žádné stránce se neobjeví `Warning`, `Fatal error` ani `TypeError`.

## Odevzdání

Práci odevzdáváte do svého repozitáře přes **Classroom 50**:

```sh
git add .
git commit -m "Cviceni 07 - vypracovano"
git push
```

Po každém pushi dostanete v pull requestu *Feedback* automatickou
zpětnou vazbu: které požadavky jsou splněné a nápovědu k těm, které ne.

## Licence

© Adam Fišer. Zadání cvičení je dostupné pod licencí [CC BY-NC-SA 4.0](LICENSE): uveďte autora a odkaz na zdroj, neužívejte komerčně, odvozená díla šiřte pod stejnou licencí.

Startovací kód a testy jsou pod licencí [MIT](LICENSE-CODE). Vlastní řešení zůstává dílem svého autora.
