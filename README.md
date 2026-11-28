# Osobní webová stránka

Responzivní osobní webová stránka vytvořená pomocí HTML a CSS. Projekt využívá CSS Media Queries pro přizpůsobení rozložení a vzhledu podle velikosti obrazovky a nastavení přístupnosti uživatele.

## Media rules

| Media rule | Popis |
|---|---|
| `@media (min-width: ...)` | Přizpůsobuje rozložení stránky různým šířkám obrazovky pomocí mobile-first přístupu. |
| `@media (prefers-color-scheme: dark)` | Automaticky přepíná stránku do tmavého barevného režimu podle nastavení systému. |
| `@media (prefers-contrast: more)` | Zvyšuje kontrast textu a pozadí, zvýrazňuje okraje a podtrhává odkazy pro lepší čitelnost. |
| `@media (prefers-reduced-motion: reduce)` | Omezuje animace, přechody a plynulé posouvání pro uživatele citlivé na pohyb. |
| `@media (prefers-reduced-transparency: reduce)` | Odstraňuje průhlednost a rozmazání prvků pro lepší čitelnost. |
| `@media (forced-colors: active)` | Přizpůsobuje barvy systémovému vysokému kontrastu, například ve Windows. |

## Kombinace nastavení

Projekt podporuje také kombinaci tmavého režimu a zvýšeného kontrastu pomocí:

`@media (prefers-color-scheme: dark) and (prefers-contrast: more)`

## Použité technologie

- HTML5
- CSS3
- CSS Grid
- Flexbox
- CSS Media Queries
