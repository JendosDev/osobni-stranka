# Osobní stránka – Jan Karel Veselý

Osobní prezentační stránka studenta IT: krátké představení, tři vybrané projekty,
přehled dovedností a kontakt. Stránka je napsaná v čistém HTML a CSS
s důrazem na přístupnost (WCAG 2.2, úroveň AA).

Nasazená verze: TODO (doplní se po nasazení na GitHub Pages)

## Media rules

| Pravidlo | Větev | Co se mění a proč |
| --- | --- | --- |
| `min-width: 40em`, `60em`, `80em` | `feature/sirka` | Navigace je na telefonu mřížkou velkých tlačítek a od 40em řádkem odkazů, fotka se postaví vedle textu, od 60em jsou projekty ve dvou a od 80em ve třech sloupcích, aby stránka dobře využila každou šířku bez vodorovného posuvníku. |
| `prefers-color-scheme: dark` | `feature/tmavy-rezim` | CSS proměnné v `:root` přepnou barvy na tmavé schéma s dostatečným kontrastem a `color-scheme` spolu se `scrollbar-color` přizpůsobí i posuvníky, aby stránka neoslňovala uživatele s tmavým systémem. |
| `prefers-contrast: more` | `feature/vyssi-kontrast` | Text dostane kontrast alespoň 7:1 (AAA), okraje jsou silnější, odkazy podtržené a za textem zmizí přechod i průhlednost, aby stránku dobře přečetli lidé se slabším zrakem. |
| `prefers-reduced-motion: reduce` | `feature/omezeny-pohyb` | Vypne se animace objevení karet, nadzvednutí karty při najetí, přechody odkazů i plynulé rolování, protože pohyb může lidem s vestibulárními potížemi způsobit nevolnost. |
| `prefers-reduced-transparency: reduce` | `feature/pruhlednost` | Poloprůhledné pozadí karet s rozostřením se nahradí plnou barvou, aby text byl čitelný i pro ty, kterým průhlednost vadí. |
| `forced-colors: active` | `feature/vynucene-barvy` | Karty, tabulka, odkazy v navigaci i fokus dostanou okraje a obrys v systémových barvách (`CanvasText`, `ButtonText`, `Highlight`), protože stíny a vlastní barvy v tomto režimu mizí. |
| `prefers-color-scheme: dark` and `prefers-contrast: more` | `feature/vyssi-kontrast` | Kombinace obou nastavení použije černé pozadí, bílý text a světlé odkazy, aby i tmavé schéma mělo kontrast na úrovni AAA. |
