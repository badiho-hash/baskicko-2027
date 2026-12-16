# AGENTS.md — závazná pravidla kontinuity projektu Baskicko 2027

**Platnost:** celý repozitář `badiho-hash/baskicko-2027`.  
**Jazyk:** čeština.  
**Zásada:** Projekt má jediný aktuální předávací dokument `PROJECT_STATUS.md`, chronologickou historii `CHANGELOG.md` a závazná pravidla v tomto `AGENTS.md`. Není dovoleno vytvářet jejich paralelní verze.

## Povinná pravidla

1. **Před každou novou úlohou** si přečti `AGENTS.md`, `PROJECT_STATUS.md` a všechny relevantní projektové soubory.
2. **Vždy navazuj na poslední platný stav projektu** a ověř současný obsah větve `main`; pokud jsou informace v rozporu, vyznač rozpor a neodhaduj, která varianta je schválená.
3. **Zachovávej schválený design, funkce, strukturu a rozhodnutí uživatele.** Schválené části neměň bez výslovného zadání.
4. **Neměň části projektu, kterých se zadání netýká.** Používej co nejmenší cílené úpravy.
5. **Nevracej se k zamítnutým nebo již nahrazeným variantám** bez výslovného souhlasu uživatele.
6. **Po každé významné úpravě automaticky aktualizuj `PROJECT_STATUS.md`**, zejména datum, verzi, stav, rozhodnutí, soubory, známé problémy, testy a další krok.
7. **Do `CHANGELOG.md` zapiš významné skutečně provedené změny** chronologicky, s daty a commit odkazy, pokud jsou dohledatelné. Nezapisuj návrhy jako dokončené implementace.
8. **Aktualizace dokumentace je povinnou součástí dokončení úkolu.** Kde je to technicky možné, zahrň ji do stejné logické sady změn jako kód. Bez zápisu do GitHubu nehlaš hotovo.
9. **Před dokončením úkolu ověř funkčnost provedených změn** přiměřeně rozsahu: struktura, syntaxe, regresní kontroly a nasazení; při dostupnosti prostředí i reálný desktopový a mobilní prohlížeč.
10. **Eviduj neprovedené testy, známé problémy a otevřené otázky** v `PROJECT_STATUS.md`. Nikdy nezaměňuj úspěšný GitHub Pages build za plně provedený uživatelský test.
11. **Nikdy neuváděj neověřené informace jako potvrzené skutečnosti.** Rozlišuj „schváleno uživatelem“, „ověřeno v kódu“, „ověřeno v produkci“, „návrh“ a „neověřeno“.
12. **Veškerou projektovou dokumentaci a komunikaci s uživatelem veď v češtině**, včetně commit zpráv, pokud tomu nebrání technické omezení.
13. **Nevkládej do dokumentace přístupové údaje, hesla, API klíče, osobní údaje ani důvěrné informace.** Stejnou zásadu aplikuj na veřejný zdrojový kód. Před publikováním prověř riziko úniku.

## Doporučený pracovní postup

1. Načti `AGENTS.md` → `PROJECT_STATUS.md` → `CHANGELOG.md` → příslušný zdrojový kód a aktuální nasazení. Ověř poslední commit a stav GitHub Pages. Prohlédni také `README.md`, pokud je relevantní.
2. Odděl **schválená rozhodnutí**, **nové zadání**, **neověřené údaje** a **zamítnuté varianty**. Zachovej stávající veřejné odkazy, údaje, mapové funkce a rozpočet, pokud uživatel výslovně nepožádá jinak.
3. Prováděj minimální změny. Hlavní web je `index.html`; soubor `index (1).html` je historická kopie a nesmí se zaměnit za produkční vstup.
4. Ověř před/po obsah `index.html`, zejména osm dní itineráře, sedm hlavních rezervací, oddělenou červenou alternativu, černý mapový bod a samostatnou černou trasu. Počet hlavních noclehů a jejich součet nesmí být navýšen o alternativu.
5. Pro routování používá web Leaflet/OpenStreetMap a veřejné OSRM. Výpadek OSRM není důkaz, že je trasa správná; náhradní spojnice musí být výslovně označena.
6. Po významné úpravě zapiš výsledky do `PROJECT_STATUS.md` a skutečnou změnu do `CHANGELOG.md`; ověř GitHub commit a případný build. Při chybě oprav, při nemožnosti opravy zdokumentuj omezení.
7. Na konci uživateli stručně uveď **co bylo skutečně uloženo**, **co bylo otestováno**, **co zůstává neověřené**, stav nasazení a odkaz na web/dokumenty.

## Veřejné publikování a ochrana soukromí

- Repozitář je **veřejný**. Tyto markdownové dokumenty jsou čitelné přímo na GitHubu a podle způsobu publikování mohou být dostupné i na webové doméně GitHub Pages; **nepředpokládej soukromí dokumentace**.
- Nezapisuj čísla rezervací, PIN, přístupové kódy do apartmánů, jména hostů, osobní kontakty, e-maily, potvrzovací PDF, údaje o platbách nebo jiné citlivé přílohy.
- Veřejné názvy ubytování, obecné plánovací údaje, adresy veřejných provozoven, názvy zastávek a agregovaný rozpočet jsou v projektu již zveřejněny pro účely cesty; jejich zpřístupnění nerozšiřuj bez zadání.
- Pokud se objeví neveřejné nebo důvěrné informace, neukládej je do tohoto repozitáře; vyžádej vhodné neveřejné úložiště, pouze pokud je skutečně potřeba.

## Stálé referenční odkazy

- Repozitář: https://github.com/badiho-hash/baskicko-2027
- Veřejný web: https://badiho-hash.github.io/baskicko-2027/
- Předávací stav: [PROJECT_STATUS.md](PROJECT_STATUS.md)
- Historie změn: [CHANGELOG.md](CHANGELOG.md)

*Tento soubor je pravidlo postupu. Konkrétní aktuální stav a schválená rozhodnutí jsou vedeny v PROJECT_STATUS.md.*
