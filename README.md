# Osobní web – Jonáš Majerle

## O projektu

Osobní webová stránka vytvořená v rámci školního projektu.

## Zveřejněný web

[Otevřít osobní web](https://jonasmajerle09-byte.github.io/PersonalWeb/)

## Použité technologie

- HTML5 – struktura a obsah stránky.
- CSS3 – vzhled a stylování.
- Flexbox – rozvržení navigace a dalších prvků.
- CSS Grid – tvorba responzivního rozvržení.
- Media Queries – přizpůsobení různým velikostem obrazovek.
- CSS proměnné – správa barev a podpora tmavého režimu.

## Responzivní zobrazení – Media Rules

| Media Rule | Účel |
|---|---|
| `@media (min-width: 40em)` | Přizpůsobení rozložení širším obrazovkám. |
| `@media (min-width: 60em)` | Další úprava rozložení pro větší displeje. |
| `@media (min-width: 80em)` | Rozšířené rozložení pro velké obrazovky. |
| `@media (prefers-color-scheme: dark)` | Podpora tmavého režimu podle nastavení systému. |
| `@media (prefers-contrast: more)` | Zvýšení kontrastu pro lepší čitelnost. |
| `@media (prefers-reduced-motion: reduce)` | Omezení animací a pohybových efektů. |
| `@media (prefers-reduced-transparency: reduce)` | Omezení průhledných prvků. |
| `@media (forced-colors: active)` | Podpora systémového režimu vynucených barev, například vysokého kontrastu ve Windows. |

## Tmavý režim a vysoký kontrast

Web podporuje světlý a tmavý režim pomocí CSS proměnných a systémových preferencí. Barvy textu a pozadí jsou přizpůsobeny zvolenému režimu tak, aby zůstala zachována čitelnost.

Důraz je kladen také na přístupnost, viditelnost klávesnicového fokusu a dostatečný kontrast jednotlivých prvků.

## Přístupnost

Podrobnější informace o kontrole přístupnosti a provedených opravách jsou uvedeny v souboru [ACCESSIBILITY.md](ACCESSIBILITY.md).