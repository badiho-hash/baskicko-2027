# CHANGELOG — Baskicko 2027

Chronologický přehled **ověřených významných změn** podle historie GitHub commitů a aktuálního zdrojového kódu. Změny jsou řazeny od nejstarších. Data jsou ve formátu českého kalendáře; u starších commitů s obecným názvem není bez podrobné analýzy jejich diffů potvrzen přesný rozsah.

## 17. 11. 2026 — první zveřejnění projektu
- Založen repozitář a vloženy počáteční webové soubory. Součástí historie je počáteční commit `cf8f36224da1dd1beee70e56dad32533cf6d51c1` a následná série commitů „Add files via upload“.
- **Neověřeno:** přesný obsah každé jednotlivé listopadové revize a okamžik první veřejné dostupnosti webu. Aktuální `README.md` potvrzuje cestu 7.–14. 5. 2027.

## 12. 12. 2026 — aktualizace ubytování a programu (verze 4.0)
- Doplněno všech **sedm hlavních rezervovaných noclehů**, adresy, časy příjezdu a odjezdu, ceny, navigační odkazy a součet hlavního ubytování.
- Upraven itinerář dle skutečných měst přespání, zejména **Calatayud** po Monasterio de Piedra.
- Commit: [`c702adc`](https://github.com/badiho-hash/baskicko-2027/commit/c702adc517b0d4941305ad5e6a6b20aba0b4d417).

## 12. 12. 2026 — oprava mapy
- Odstraněn nadbytečný/starý mapový bod **Nuévalos**, který neměl odpovídající denní úsek; opravena ochrana při tvorbě značek a popisky.
- Commit: [`13bad72`](https://github.com/badiho-hash/baskicko-2027/commit/13bad72505093c8f21ed618546ed437e4458b2fd).

## 13. 12. 2026 — rezervovaná alternativa San Sebastián (verze 4.1)
- Přidána červeně odlišená karta alternativního ubytování na noc **8.–9. 5. 2027**; černý mapový bod s bílou ikonou, veřejné odkazy, podmínky storna a oddělení od hlavního rozpočtu.
- Zachováno hlavní ubytování v Zarautzu; doladěno umístění alternativy v sobotním itineráři.
- Commity: [`4cc037f`](https://github.com/badiho-hash/baskicko-2027/commit/4cc037fa15157f4eace84e07257898310208572b), [`79e13cb`](https://github.com/badiho-hash/baskicko-2027/commit/79e13cb9b0c5bc07901daec7972e2e923e344aa3).

## 13. 12. 2026 — černá alternativní silniční trasa (verze 4.2)
- Přidán samostatný **černý přerušovaný úsek Zarautz → San Sebastián** po silnicích (při dostupnosti OSRM).
- Úsek je vidět u celé cesty i při volbě **8. 5.**; původních šest denních barevných tras zůstalo beze změny.
- Commit: [`a240c6a`](https://github.com/badiho-hash/baskicko-2027/commit/a240c6ad75ca066fbe7f3d25b2c9eec5121dd531).
- Nasazení pro tento commit: [GitHub Pages — úspěšně dokončeno](https://github.com/badiho-hash/baskicko-2027/actions/runs/49104831035). **Vizuální a interakční test desktop/mobil nezávisle nepotvrzen.**

## 16. 12. 2026 — první předávací dokument
- Založen `PROJECT_STATUS.md` verze **1.0**, který rekapituluje stav aplikace, schválené údaje, neměnné části a otevřené otázky.
- Commit: [`3d28eaa`](https://github.com/badiho-hash/baskicko-2027/commit/3d28eaae3b79d6a70ce5d7dfeabcdb2339ae272f).
- Příslušný build GitHub Pages: [úspěšně dokončen](https://github.com/badiho-hash/baskicko-2027/actions/runs/49748103654).

## 16. 12. 2026 — zavedení úplného systému kontinuity
- Zaveden závazný `AGENTS.md` se třinácti pravidly a pracovním postupem.
- Doplněn `PROJECT_STATUS.md` o architekturu, soupis souborů, stav testů a nasazení, pravidla správy dokumentace a bezpečnostní upozornění.
- Založen tento chronologický `CHANGELOG.md`.
- **Bez změny funkčnosti a vzhledu `index.html`.** Nové commity dokumentace je možné ověřit v historii repozitáře.
