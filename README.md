# GD Druckguss – web

Statická jednostránková prezentace GD Druckguss s.r.o. (tlakové lití zinku, Vodňany) postavená podle finálního návrhu ve Figmě (`druckguss-finale`).

- `index.html` – celá stránka (HTML + CSS + JS v jednom souboru)
- `assets/` – fotky, ikony, loga (SVG), hero video (`hero.mp4`, smyčka, bez zvuku) + poster
- Jazyky CZ / DE / EN – přepínač v navigaci a patičce, přímý odkaz přes `#de` / `#en`

## Před spuštěním doplnit
- `[č. p.]` v adrese, `IČO [DOPLNIT]`, blok `[PUBLICITA EU]`
- Odkazy Kariéra, ISO 9001, ISO 14001, Technický list, GDPR (zatím `#`)
- Obrázky v `assets/` jsou v rozlišení 1× – nahradit exporty 2× z Figmy (stejné názvy souborů)

## Efekty
- Hero: video na pozadí ve smyčce (pauzuje se mimo obrazovku), parallax, nájezd textu po slovech
- Postupné odkrývání obsahu při scrollu, kreslení linek a modrých akcentů, počítadla (30+, 13)
- Parallax fotky s formou a 3D objektů (kapka, žárovka, list), skrývání navigace při scrollu dolů, progress bar
- Vše se vypíná při `prefers-reduced-motion`
