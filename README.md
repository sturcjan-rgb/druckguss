# GD Druckguss – web

Statická jednostránková prezentace GD Druckguss s.r.o. (tlakové lití zinku, Vodňany) postavená podle finálního návrhu ve Figmě (`druckguss-finale`).

- `index.html` – celá stránka (HTML + CSS + JS v jednom souboru)
- `assets/docs/` – certifikáty ISO 9001 a ISO 14001 v CZ/DE/EN (odkaz ke stažení se mění podle jazyka webu)
- `assets/` – favicon (převzatý ze starého webu), fotky, ikony, loga (SVG), hero video (`hero.mp4`, smyčka, bez zvuku) + poster
- Jazyky CZ / DE / EN – přepínač v navigaci a patičce, přímý odkaz přes `#de` / `#en` (bez hashe vždy čeština)

## Před spuštěním doplnit
- (adresa a IČO doplněny z certifikátů)
- Odkazy Kariéra, Technický list, GDPR (zatím `#`)
- Obrázky v `assets/` jsou v rozlišení 1× – nahradit exporty 2× z Figmy (stejné názvy souborů)

## Efekty
- Hero: video na pozadí ve smyčce (pauzuje se mimo obrazovku), parallax, nájezd textu po slovech
- Postupné odkrývání obsahu při scrollu, kreslení linek a modrých akcentů, počítadla (30+, 13)
- Parallax fotky s formou a 3D objektů (kapka, žárovka, list), skrývání navigace při scrollu dolů, progress bar
- Vše se vypíná při `prefers-reduced-motion`
