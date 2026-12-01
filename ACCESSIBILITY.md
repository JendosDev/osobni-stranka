# Zpráva o přístupnosti

Stránka byla testována lokálně (Chrome, Lighthouse 12.8, axe-core 4.10, WAVE,
test klávesnicí) a výsledky jsou zapsané níže.

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 (Best Practices 96 kvůli chybě 404 favicon.ico v konzoli) | 100 (Performance 96, Best Practices 100, SEO 100) |
| WAVE (Errors a Contrast Errors) | – (spuštěno až po opravách) | 0 Errors, 0 Contrast Errors, 0 Alerts |
| axe-core | 1 chyba: landmark-unique (region tabulky měl stejný název jako sekce) | 0 chyb |
| Test klávesnicí | Po Enter na „Přejít na obsah“ zůstal fokus na `body`, další Tab skočil znovu do navigace | Fokus po Enter přejde na `main`, další Tab pokračuje v obsahu; fokus je vždy viditelný (obrys 3 px) a nikde nevzniká past |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Region s tabulkou dovedností měl stejný přístupný název jako sekce (oba `aria-labelledby="dovednosti-nadpis"`), čtečka hlásila dvě stejné oblasti | axe-core (landmark-unique) | `9365787` | 1.3.1, 4.1.2 |
| Odkaz „Přejít na obsah“ jen posunul stránku, fokus zůstal na začátku, takže další Tab vedl zpět do navigace | Test klávesnicí | `2462af6` | 2.4.1, 2.4.3 |
| Anglické slovo „calisthenics“ v českém textu nebylo označené jazykem, čtečka ho četla česky | Ruční kontrola textu | `33829e2` | 3.1.2 |
| Po vyřešení konfliktu měly odkazy barvu `#3b82f6` s kontrastem jen 3,52 : 1 na pozadí `#f8fafc` | Výpočet kontrastního poměru podle vzorce WCAG | `b71243e` | 1.4.3 |
| Prohlížeč hledal `favicon.ico` a v konzoli byla chyba 404 | Lighthouse (Best Practices: errors-in-console) | `ea16bb4` | – (best practice) |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí `#0f172a`, světlý text (17 : 1), odkazy `#93c5fd` (8,1 : 1), tmavý posuvník | Ano |
| prefers-contrast: more | Bílé pozadí, černý text, tmavě modré podtržené odkazy, silnější okraje, bez přechodu a průhlednosti; s tmavým režimem černé pozadí a bílý text | Ano |
| prefers-reduced-motion: reduce | Karty se neanimují ani nenadzvedávají, odkazy nemají přechod, rolování po kotvách je okamžité | Ano |
| prefers-reduced-transparency: reduce | Karty mají plné neprůhledné pozadí bez rozostření | Ano |
| forced-colors: active | Karty, tabulka a navigace mají okraje v systémových barvách, fokus je vidět v barvě `Highlight` | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky mají výstižný `alt`, dekorativní obrázky na stránce nejsou |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není audio ani video |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není video |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není video |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živé vysílání |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není video |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantické `header`, `nav`, `main`, `section`, `article`, `footer`, hierarchie nadpisů h1–h3, tabulka s `caption` a `th scope`, kontakt v `address` |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v kódu odpovídá vizuálnímu pořadí, CSS mřížka obsah nepřehazuje |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádný pokyn nespoléhá jen na tvar, polohu nebo zvuk |
| 1.3.4 | Orientation | AA | Splněno | Stránka funguje na výšku i na šířku, orientace není zamčená |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce není formulář |
| 1.4.1 | Use of Color | A | Splněno | Odkazy v textu jsou podtržené, navigace je zřejmá z umístění, informace nenese jen barva |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce není zvuk |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Text 17 : 1, šedý text 7,2 : 1, odkazy 6,4 : 1 (tmavý režim 8,1 : 1); opraveno v `b71243e` |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti v rem/em, při zoomu 200 % se nic neořízne ani nepřekrývá |
| 1.4.5 | Images of Text | AA | Splněno | Text je skutečný text, obrázky textu se nepoužívají |
| 1.4.10 | Reflow | AA | Splněno | Mobile first rozvržení, na šířce 320 px nevzniká vodorovný posuvník, široká tabulka je v posuvném regionu |
| 1.4.11 | Non-text Contrast | AA | Splněno | Obrys fokusu 4,8 : 1 (tmavý režim 10,7 : 1), ovládací prvky jsou rozpoznatelné textem |
| 1.4.12 | Text Spacing | AA | Splněno | Po nastavení rozestupů dle WCAG (řádkování 1,5, písmena 0,12 em, slova 0,16 em) se nic neořízlo, test na 320 px |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Na stránce nejsou tooltipy ani obsah zobrazený při najetí nebo fokusu |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy i posuvný region tabulky (`tabindex="0"`) jsou dosažitelné klávesou Tab |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus nikde neuvízne, Tab projde celou stránku a vrátí se do prohlížeče |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá jednoznakové klávesové zkratky |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka nemá žádné časové limity |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Jediná animace (objevení karet) trvá 0,5 s a při omezeném pohybu je vypnutá |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Nic na stránce nebliká |
| 2.4.1 | Bypass Blocks | A | Splněno | Odkaz „Přejít na obsah“ přesune fokus do `main` (`2462af6`), stránka má orientační oblasti |
| 2.4.2 | Page Titled | A | Splněno | `<title>Jan Karel Veselý – osobní stránka</title>` |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu: přeskočení, navigace, obsah, patička; po přeskočení pokračuje v obsahu |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů jsou výstižné (název sekce, e-mail, profil GitHub) |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web má jedinou stránku, navigace odkazuje na všechny její sekce |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy sekcí a popisek tabulky popisují obsah |
| 2.4.7 | Focus Visible | AA | Splněno | `:focus-visible` má obrys 3 px v barvě `--focus-ring` |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nemá pevnou hlavičku ani překryvy, zaostřený prvek není zakrytý |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Žádná funkce nepoužívá vícebodová gesta ani tažení po dráze |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují až po uvolnění tlačítka (výchozí chování prohlížeče) |
| 2.5.3 | Label in Name | A | Splněno | Přístupný název odkazů je shodný s viditelným textem |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Nic se neovládá pohybem zařízení |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce není žádné přetahování |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigace na mobilu má výšku 2,75 rem (44 px), na desktopu přes 24 px; odkazy v textu jsou výjimka |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | `<html lang="cs">` |
| 3.1.2 | Language of Parts | AA | Splněno | Anglické slovo má `<span lang="en">` (`33829e2`) |
| 3.2.1 | On Focus | A | Splněno | Fokus nezpůsobí žádnou změnu kontextu |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou formulářové prvky |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web má jedinou stránku, navigace se neopakuje na dalších stránkách |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Web má jedinou stránku, stejné funkce se neopakují |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Web má jedinou stránku; kontakt je vždy v sekci Kontakt |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není formulář |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce není formulář |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce není formulář |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka nezpracovává právní, finanční ani jiná data |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce není vícekrokový proces ani formulář |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nemá přihlášení |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Nativní HTML prvky; posuvný region má roli a název z popisku tabulky (`9365787`) |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nezobrazuje stavové zprávy |
