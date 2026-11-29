# Zpráva o přístupnosti

Příklady řádků byly nahrazeny výsledky kontroly zdrojového kódu. Byly zaznamenány čtyři nálezy a jejich opravy v samostatných commitech.
## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Obrázky měly prázdné nebo nedostatečně popisné alternativní texty | Kontrola HTML | `34460da` | 1.1.1 |
| Barva odkazu při najetí myší měla nedostatečný kontrast v tmavém režimu | Kontrola CSS | `e10b419` | 1.4.3 |
| Indikátor fokusu byl v tmavém režimu černý a špatně viditelný | Kontrola CSS | `aec8621` | 2.4.7 |
| Klikací plocha e-mailového odkazu byla příliš malá | Kontrola CSS | `0ad6352` | 2.5.8 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| `prefers-color-scheme: dark` | CSS obsahuje tmavé barevné schéma, světlý text a upravené barvy odkazů a fokusu. | Implementováno v CSS |
| `prefers-contrast: more` | CSS obsahuje vysoce kontrastní černobílé schéma a výraznější obrysy.| Implementováno v CSS |
| `prefers-reduced-motion: reduce` | CSS vypíná animace a přechody a omezuje plynulé posouvání.| Implementováno v CSS |
| `prefers-reduced-transparency: reduce` | CSS nastavuje neprůhledné pozadí karet a vypíná průhledné efekty.| Implementováno v CSS |
| `forced-colors: active` | CSS používá systémové barvy operačního systému pro text, pozadí, odkazy a fokus.| Implementováno v CSS |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).

Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium 4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

Hodnocení vychází z kontroly HTML a CSS zdrojového kódu.

- **Splněno**: požadavek je podle kontroly zdrojového kódu implementován.
- **Nevztahuje se**: daná funkce nebo obsah se na stránce nevyskytuje.
- **Nesplněno**: kritérium není splněno.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Obrázky mají alternativní texty popisující jejich obsah. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není předem nahraný zvuk ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předem nahraná videa se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předem nahraná multimédia. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje předem nahraná videa. |
| 1.3.1 | Info and Relationships | A | Splněno | Používají se sémantické HTML prvky, nadpisy, popisky tabulky a záhlaví sloupců a řádků. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí obsahu v HTML odpovídá logickému pořadí čtení. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Informace nejsou předávány pouze pomocí barvy, tvaru nebo polohy. |
| 1.3.4 | Orientation | AA | Splněno | Responzivní rozložení není omezeno na jednu orientaci obrazovky. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje formulářová vstupní pole. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené, takže nejsou rozpoznatelné pouze podle barvy. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se automaticky nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | CSS definuje kontrastní barevné kombinace pro světlý i tmavý režim. Při najetí myší se mění pouze tloušťka podtržení odkazu. |
| 1.4.4 | Resize Text | AA | Splněno | Text používá relativní jednotky a rozložení stránky je responzivní. |
| 1.4.5 | Images of Text | AA | Splněno | Obrázky slouží jako ukázky projektů, nikoli jako náhrada běžného textového obsahu. |
| 1.4.10 | Reflow | AA | Splněno | CSS používá responzivní rozložení, procentuální šířky a omezení šířky obrázků. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Odkazy jsou podtržené a indikátor fokusu má výrazný obrys. |
| 1.4.12 | Text Spacing | AA | Splněno | Text není omezen pevnou výškou prvků a používá relativní velikosti. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Při najetí myší nebo zaměření se nezobrazuje žádný další obsah. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Navigace používá standardní HTML odkazy ovladatelné klávesnicí. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Stránka neobsahuje vlastní ovládací prvky, které by mohly uzamknout fokus. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka neobsahuje klávesové zkratky založené na jednotlivých znacích. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce nejsou časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Stránka neobsahuje automaticky se pohybující nebo aktualizující obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je odkaz pro přeskočení navigace a přechod k hlavnímu obsahu. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný titulek v elementu `title`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí prvků v HTML odpovídá logickému pořadí procházení stránky. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Navigační odkazy mají srozumitelné názvy a e-mailový odkaz obsahuje e-mailovou adresu. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jedná se o jednostránkovou prezentaci bez dalších samostatných stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy a popisky jednotlivých sekcí jasně popisují jejich obsah. |
| 2.4.7 | Focus Visible | AA | Splněno | Prvky mají viditelný indikátor fokusu pomocí `:focus-visible`. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nepoužívá pevné ani překrývající se prvky, které by běžně zakrývaly zaměřený prvek. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje ovládání pomocí složitých nebo vícedotykových gest. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Interaktivní prvky používají standardní HTML odkazy bez vlastních akcí spouštěných pouze při stisku. |
| 2.5.3 | Label in Name | A | Splněno | Viditelné názvy odkazů odpovídají jejich přístupným názvům. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka neobsahuje funkce ovládané pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka neobsahuje prvky vyžadující přetahování. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Klikací plochy odkazů byly zvětšeny pomocí vnitřního odsazení, včetně e-mailového odkazu. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | HTML element `html` obsahuje atribut `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Stránka neobsahuje souvislé pasáže v jiném jazyce. |
| 3.2.1 | On Focus | A | Splněno | Zaměření prvku nezpůsobuje automatickou změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka neobsahuje vstupní pole. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Navigace má na stránce stabilní pořadí. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné typy prvků používají srozumitelné a konzistentní označení. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka neobsahuje funkci nápovědy, kterou by bylo nutné zobrazovat konzistentně. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje formuláře, ve kterých by mohly vznikat chyby při zadávání údajů. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje vstupní pole vyžadující popisky nebo instrukce. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formuláře ani procesy zadávání údajů. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí právní, finanční ani jiné datové transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje procesy, při kterých by uživatel musel opakovaně zadávat stejné údaje. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka neobsahuje přihlašování ani ověřování uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Stránka používá nativní HTML prvky a jejich standardní sémantiku. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka neobsahuje dynamické stavové zprávy. |

## Závěr

Při kontrole zdrojového kódu byly identifikovány a opraveny čtyři problémy týkající se alternativních textů obrázků, kontrastu odkazů, viditelnosti fokusu a velikosti klikacích ploch.

Stránka obsahuje sémantickou strukturu HTML, responzivní rozložení, odkaz pro přeskočení navigace a podporu nastavení přístupnosti prostřednictvím CSS media queries.