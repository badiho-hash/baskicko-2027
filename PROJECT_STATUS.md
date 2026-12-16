# PROJECT_STATUS — Baskicko květen 2027

**Poslední aktualizace:** 16. 12. 2026  
**Stav dokumentu:** v1.1 — rozšířený souhrn po zavedení AGENTS.md a CHANGELOG.md; původní platná rozhodnutí zachována.  
**Autoritativní zdroj implementace:** `main/index.html` v [badiho-hash/baskicko-2027](https://github.com/badiho-hash/baskicko-2027).  
**Web:** https://badiho-hash.github.io/baskicko-2027/  
**DŮLEŽITÉ:** Toto je **veřejný** dokument ve veřejném repozitáři. Nezapisovat sem PIN, čísla rezervací, soukromé kontakty, jména rezervujících, přístupové kódy ani platební informace.

## 1. Cíl projektu

Udržovat jediný mobilně čitelný, bezplatný a snadno sdílitelný cestovatelský web pro čtyři kamarády na cestu do severního Španělska **7.–14. května 2027** (osm kalendářních dní, sedm nocí). V jednom místě mít itinerář, fotografie, barevné silniční trasy, ubytování, ceny, alternativy a přehled změn. Kamarádi web pouze čtou; úpravy provádí správce přes GitHub / propojený ChatGPT.

## 2. Aktuální ověřený stav

- Aktuální verze v `index.html`: **4.2**, ověřeno přímým načtením GitHubu 16. 12. 2026.
- Repo: `badiho-hash/baskicko-2027`, výchozí větev `main`, veřejný statický web publikovaný přes GitHub Pages.
- Technický základ: jeden HTML soubor s vloženým CSS a JavaScriptem, Leaflet / OpenStreetMap a silniční routování přes veřejnou službu OSRM. Není zapotřebí placené služby, Lovable ani Codex.
- Zdroj obsahuje osm dní programu, sedm hlavních potvrzených rezervací a **jednu samostatnou rezervovanou alternativu** pro noc 8.–9. 5.
- Mapové ovládání: přepínání celkové trasy / jednotlivých jízdních dnů 8.–13. 5., automatické přiblížení, barevné úseky po silnicích, body ubytování a navigační odkazy; pokud není OSRM dostupné, mohou se zobrazit náhradní spojnice.
- Alternativa San Sebastián: červená karta, samostatný **černý bod s bílou ikonou ubytování** na GPS **43.312550, -1.956083**; samostatný **černý přerušovaný silniční úsek Zarautz → San Sebastián**. Ukazuje se při výběru dne 8. 5. a celé trasy; **není součástí hlavní trasy**.
- Poslední změna kódu pro černou trasu: commit `a240c6ad75ca066fbe7f3d25b2c9eec5121dd531` (13. 12. 2026).
- Stav GitHub Pages pro tento commit: workflow „pages build and deployment“ **completed / success**, běh https://github.com/badiho-hash/baskicko-2027/actions/runs/49104831035 ; ověřeno 16. 12. 2026.
- **Omezení ověření:** úspěšný GitHub Pages build dokládá nasazení; není tím potvrzena nezávislá vizuální a interakční kontrola všech funkcí v reálném mobilním/desktopovém prohlížeči ani aktuální dostupnost veřejného OSRM a externích fotografií.

## 3. Schválená rozhodnutí a parametry cesty

**Závazné:**
- Termín **7.–14. 5. 2027**, **4 dospělí**, přílet i odlet **Bilbao**.
- Auto se vyzvedává **8. 5.** a vrací **13. 5.**; první příletový den bez přesunů autem.
- Preferované denní jízdní vzdálenosti kolem **100 km**, maximum původně **200 km**; zařazení Monasterio de Piedra vyžádalo odsouhlasený kompromis delších úseků, zejména 10. 5. Neuvádět neověřené kilometrové hodnoty jako přesná měření.
- Výlet má kombinovat pobřeží, krátké smysluplné procházky, města a večery v pěší dostupnosti restaurací a barů. Přednost mají ubytování v živějších městech, kde po zaparkování není potřeba znovu řídit.
- **Monasterio de Piedra 10. 5.**, poté nocleh v **Calatayudu**.
- Zachovat již rezervované hlavní noclehy, jejich data, všech osm dní a aktuální trasy bez výslovného zadání.
- Alternativní rezervace San Sebastián **nenahrazuje** hlavní nocleh Zarautz; je červeně značená, její mapový bod i odbočka jsou černé a cena se **nezapočítává** do hlavního ubytovacího rozpočtu.
- Web na **GitHub Pages zdarma**, mobilně čitelný, bez nutnosti přihlášení kamarádů; jedna stabilní adresa; změny se nasazují do existujícího repozitáře.

**Platný denní návrh realizovaný ve webu (zastávky a noclehy):**

| Den | Datum | Program / přejezd | Hlavní nocleh |
|---|---|---|---|
| 1 | Pá 7. 5. | Přílet, Bilbao / Casco Viejo a pintxos | Bilbao |
| 2 | So 8. 5. | Bilbao → Gaztelugatxe → Mundaka → Zumaia → Getaria → Zarautz | Zarautz |
| 3 | Ne 9. 5. | Zarautz → San Sebastián → Pamplona | Pamplona |
| 4 | Po 10. 5. | Pamplona → Monasterio de Piedra → Calatayud | Calatayud |
| 5 | Út 11. 5. | Calatayud → Olite → Tafalla | Tafalla |
| 6 | St 12. 5. | Tafalla → Laguardia → Logroño | Logroño |
| 7 | Čt 13. 5. | Logroño → Vitoria-Gasteiz → Bilbao; vrácení auta | Bilbao |
| 8 | Pá 14. 5. | Odlet z Bilbaa | — |

**Hlavní rezervace dle uživatelem poskytnutých potvrzení a webu (7 nocí):**

| Datum | Město | Ubytování | Cena celkem za 4 |
|---|---|---|---:|
| 7.–8. 5. | Bilbao | NEW Apartamento céntrico P&M | 172,00 € |
| 8.–9. 5. | Zarautz | Ekia Pentsioa | 302,10 € |
| 9.–10. 5. | Pamplona | Antique Pamplona Tres Reyes Apartments | 143,10 € |
| 10.–11. 5. | Calatayud | Nuevo Apartamento en Calatayud | 134,40 € |
| 11.–12. 5. | Tafalla | Hostal Ainhoa | 146,00 € |
| 12.–13. 5. | Logroño | MURALLAS DE REVELIN & LAUREL -casco antiguo- | 117,00 € |
| 13.–14. 5. | Bilbao | 2 Habitaciones privadas con 1 baño privado, salon y cocina | 140,00 € |

Hlavní součet **1 154,60 €**, **288,65 € / osoba**, průměrně **164,94 € / noc** za čtyři. Souhrn ve webu se počítá z cen sedmi hlavních rezervací, nikoli z alternativy. „Rezervováno“ není totéž co „zaplaceno“; aktuální úhrady nejsou ověřeny.

**Samostatná rezervovaná alternativa (nikoli osmý hlavní nocleh):**
- **8.–9. 5. 2027, San Sebastián**, `Confortable y luminoso alojamiento exterior en San Sebastián`, Castilla Kalea 10 bajo, 20015 San Sebastián.
- 4 dospělí, apartmán se 2 ložnicemi, 1 noc, celkem **296 € / 7 246,67 Kč**, na osobu **74 € / 1 811,67 Kč**.
- Check-in od 16:00; check-out do 12:00. Bez stravování; Wi-Fi zdarma; veřejné parkování v okolí bez garance místa; přízemí, vybavená kuchyně a další běžné vybavení.
- Bezplatné storno do **23. 4. 2027, 23:59**; od **24. 4.** storno **225,50 €**; termín nelze změnit. Před příjezdem oznámit předpokládaný čas.
- Veřejný odkaz: https://www.booking.com/hotel/es/confortable-y-luminoso-alojamiento-exterior-en-san-sebastian.html
- Černá alternativní mapa od **Zarautzu** k uvedené GPS, bez zásahu do barevné hlavní trasy.

## 4. Dokončené úkoly

1. Bezplatný sdílený web přes GitHub Pages, původně vytvořený a zveřejněný.
2. Mobilní design, galerie fotografií míst, program osmi dnů a deník změn.
3. Interaktivní Leaflet mapa a přepínání barevných denních silničních tras (OSRM).
4. Zařazení Monasterio de Piedra na 10. 5. a logistická úprava itineráře při zachování osmi dnů.
5. Posun preferovaných noclehů k restauracím a barům: Zarautz, Pamplona, Calatayud, Tafalla, Logroño a Bilbao.
6. Zpracování sedmi hlavních rezervací včetně adres, časů, cen, navigace a součtu; oprava následné chyby mapy se starým bodem Nuévalos.
7. Propojení účtu GitHub pro úpravy přímo z ChatGPT, dřívější úspěšné zápisy do `main/index.html`.
8. Přidání červeně odlišené rezervované alternativy v San Sebastiánu s černým mapovým bodem a samostatnou černou trasou ze Zarautzu (verze 4.2).
9. Ověření úspěšného nasazení posledního commitu verze 4.2 na GitHub Pages.
10. Inicializace této kontinuity založením `PROJECT_STATUS.md` dne 16. 12. 2026.
11. Dokončení druhé fáze kontinuity: závazný `AGENTS.md`, chronologický `CHANGELOG.md` a doplněný `PROJECT_STATUS.md` dne 16. 12. 2026. **Funkční kód se neměnil.**

## 5. Architektura a aktuální soubory, verze a odkazy

**Architektura aplikace (ověřeno v repozitáři 16. 12. 2026):**
- Statický web ve veřejném repozitáři GitHub, větev `main`, nasazení přes GitHub Pages (workflow „pages build and deployment“).
- Produkční vstup je kořenový `index.html`, kde jsou společně HTML, CSS a JavaScript.
- Interaktivní mapa používá **Leaflet 1.9.4**, mapové dlaždice **OpenStreetMap** a silniční geometrii přes veřejné demo **OSRM**. Při výpadku routování může web kreslit pouze orientační náhradní spojnici.
- Data o dni, trase, ceně a noclezích jsou přímo v `index.html`; **nejde o oddělenou databázi ani redakční systém**.
- Galerie načítá externí fotografie; fungování těchto externích služeb nebylo při dokumentačním úkolu kompletně testováno.
- Pro správu dalších změn jsou v kořeni soubory `AGENTS.md` (pravidla), `PROJECT_STATUS.md` (poslední stav) a `CHANGELOG.md` (historie).
- **Veřejnost:** i markdownové soubory jsou veřejně čitelné na GitHubu a mohou být vystaveny přes GitHub Pages. Nesmí se do nich přidávat soukromé údaje.


| Soubor / místo | Platný stav | Význam |
|---|---|---|
| `main/index.html` | **v4.2**, aktuální kód; Git blob v okamžiku kontroly `7b43be0ceb1540495975f8c13e1e8d40b203afd4` | **Jediný hlavní soubor aplikace**, měnit cíleně |
| `main/README.md` | současný krátký popis projektu | Nepotřebuje měnit |
| `main/index (1).html` | starší duplicitní soubor; aktuálně není entry point GitHub Pages | Nepoužívat místo `index.html`, nemaž bez výslovného zadání |
| `main/PROJECT_STATUS.md` | **v1.1**, tento dokument | Jediný platný předávací souhrn |
| `main/AGENTS.md` | **v1.0**, nově zaveden | Závazné postupy a ochrana kontinuity |
| `main/CHANGELOG.md` | **v1.0**, nově zaveden | Chronologický přehled provedených změn |

- Repozitář: https://github.com/badiho-hash/baskicko-2027
- Produkční web: https://badiho-hash.github.io/baskicko-2027/
- Mapa: https://badiho-hash.github.io/baskicko-2027/#mapa
- Ubytování: https://badiho-hash.github.io/baskicko-2027/#ubytovani
- Poslední úspěšný deploy verze 4.2: https://github.com/badiho-hash/baskicko-2027/actions/runs/49104831035
- Referenční dokument předchozích rezervací: soubor uživatele **`ubytování Španělsko.docx`** z projektu / konverzace; **není součástí veřejného GitHubu**. V dalších chatech je potřeba jej znovu dohledat, pokud se budou ověřovat podrobné soukromé údaje; nikdy jej nekopírovat do veřejného webu.

## 6. Co se nesmí změnit bez výslovného zadání

- Termín 7.–14. 5. 2027, čtyři účastníci, osm dní / sedm hlavních nocí, přílet/odlet Bilbao a užívání auta 8.–13. 5.
- Potvrzených sedm hlavních ubytování, jejich data a ceny.
- Monasterio de Piedra 10. 5. a všechny schválené zastávky původního programu.
- Existující vzhled, galerie, mapa, denní barevné silniční trasy, výběr dne, mobilní čitelnost a stálá webová adresa.
- Samostatná alternativa San Sebastián (červená karta, černý bod a černá trasa); neměnit hlavní nocleh Zarautz ani hlavní rozpočet.
- Bezplatný hosting a technologie.
- Bezpečnost: nezveřejňovat identifikační a přístupové údaje rezervací ani osobní kontakty.
- Žádné automatické zrušení rezervací nebo změny jejich termínů na základě úpravy webu.

## 7. Zamítnuté či nahrazené varianty

- Placený **Lovable** zamítnut; požadováno bezplatné řešení. Codex není podmínkou správy webu.
- Jednoduchý sdílený Google dokument jako **hlavní dlouhodobý výstup** nahrazen veřejnou cestovatelskou stránkou na GitHub Pages (dřívější dokument případně existuje samostatně).
- Pro noc u Monasterio de Piedra se původně hledalo levné **jedno čtyřlůžkové** soukromé ubytování do 120 € v Nuévalos; tato předběžná varianta byla **nahrazena skutečnou rezervací v Calatayudu za 134,40 €**. Nevracet ji jako aktuální nocleh.
- Původní návrhy přespání **Getaria/Zumaia, Nuévalos, Olite a Laguardia** byly nahrazeny potvrzenými rezervacemi **Zarautz, Calatayud, Tafalla a Logroño**. Jako denní zastávky však Getaria, Olite a Laguardia zůstávají.
- Alternativní San Sebastián **nebyl zvolen jako náhrada Zarautzu**; není potvrzeno, která z obou rezervací pro noc 8.–9. 5. bude nakonec využita.
- Nejsou doloženy další definitivně zamítnuté aktivity; jejich absenci v aktuální trase nevykládat jako zákaz pro budoucí návrhy.

## 8. Otevřené otázky a nedokončené úkoly

**Skutečně neověřené / otevřené:**
- Které ubytování 8.–9. 5. bude využito (Zarautz vs. alternativa San Sebastián); obě rezervace zatím evidovat.
- Prohlížečové testy verze 4.2 na mobilu a desktopu včetně černé silniční alternativy, tlačítek navigace, dostupnosti externích fotografií a odezvy OSRM; **GitHub Pages build success není automaticky totéž co kompletní funkční test**.
- Externí cestovní rezervace: přesné časy letů, detaily vyzvednutí/vrácení auta, aktuální zaplacení ubytování; nebylo znovu ověřeno.
- Dostupnost vstupu / případné povinné rezervace Monasterio de Piedra a Gaztelugatxe v konkrétní den; ověřovat aktuálně.
- Doplnění kratších procházek, jeskyně či nenáročného canyoningu: původně projevený zájem, ale **nejsou zakomponovány jako schválené rezervované aktivity**.
- Přesné GPS některých **hlavních** noclehů: ve webu jsou orientační městské polohy, navigační tlačítka používají plné adresy.
- Pro alternaci je popsaný silniční úsek Zarautz → San Sebastián; není potvrzený jako závazná změna celé další denní trasy.
- Prodloužené denní přesuny při zařazení Monasterio de Piedra; ověřit časy a vzdálenosti podle definitivní silniční navigace.
- Stav plateb/storen nelze odvodit jen ze stavu rezervace. Nezveřejňovat jejich privátní detaily.

## 9. Stav testování, nasazení a známé problémy

**Ověřeno při zavedení dokumentace 16. 12. 2026:**
- GitHub `main/index.html` obsahuje **verzi 4.2** a Git blob `7b43be0ceb1540495975f8c13e1e8d40b203afd4`.
- Obsah souboru vykazuje **7 hlavních ubytovacích karet, 1 alternativní kartu, 6 hlavních mapových úseků a samostatnou černou alternativní trasu**.
- Poslední předchozí nasazení dokumentace (commit `3d28eaa`) i nasazení verze 4.2 (commit `a240c6a`) mají na GitHub Actions výsledek **completed/success**.
- Tento dokumentační úkol nevyžaduje změnu `index.html`. Po jeho dokončení je třeba znovu ověřit, že blob `index.html` zůstal shodný. Dokumentační commity mohou také spustit GitHub Pages build.

**Netestováno / nelze vyvozovat:**
- Neproběhl nový vizuální a interakční test funkčnosti mapy na skutečném desktopovém a mobilním prohlížeči.
- Není průběžně ověřena dostupnost externích mapových dlaždic, routovacího API, fotografií či všech externích odkazů.
- Úspěšný Pages build není důkaz plné uživatelské funkčnosti.

**Známá omezení a rizika:**
- Veřejná služba OSRM může být nedostupná; pak aplikace použije náhradní, ne nutně silniční spojnici.
- Některé hlavní značky ubytování jsou orientačně umístěny podle měst, nikoli přesných adres.
- Dvě rezervace na noc 8.–9. 5. musí zůstat alternativami, dokud uživatel nerozhodne; hrozí duplicitní skutečné náklady, ale alternativa se do souhrnu webu záměrně nezapočítává.
- Projekt je veřejný; dokumentace není tajná. Není zaručeno, že přímé URL markdownových souborů nebudou na GitHub Pages přístupné.

## 10. Pravidla pro další práci a aktualizace

1. Na začátku nové úlohy vždy nejprve načíst **`AGENTS.md` a nejnovější `PROJECT_STATUS.md` i `CHANGELOG.md` z větve `main`**, poté ověřit skutečnou podobu relevantních souborů (`index.html`, repo, deploy). Pokud je rozpor, nepřepisovat schválené skutečnosti a rozpor výslovně popsat.
2. Před úpravou webu přečíst aktuální `index.html`, nepracovat se starou staženou verzí. Nepřepisovat soubor bez aktuálního Git SHA. Zachovat staré funkce.
3. Po každé významné úpravě: provést cílené kontroly, commit, znovu přečíst z GitHubu; zkontrolovat GitHub Pages Actions. Rozlišovat „uloženo do GitHubu“, „nasazení úspěšné“ a „ověřeno v prohlížeči“.
4. **Bez změny schválení** neprovádět re-design, změnu hlavních noclehů, přesuny dnů ani odstraňování aktivit. Alternativní možnosti vždy evidovat odděleně od hlavního plánu a rozpočtu.
5. Při dokončení významného úkolu **aktualizovat tento jediný `PROJECT_STATUS.md` a zaznamenat provedené změny do `CHANGELOG.md`**: datum, stav a verzi, rozhodnutí, dokončenou práci, změněné soubory/SHA, neměnné části, zamítnuté varianty, otevřené body a nejbližší krok. Udržovat jediný autoritativní dokument; nevytvářet paralelní `PROJECT_STATUS_v2.md` apod.
6. Při nedostupnosti zápisu připravit úplný text aktualizace pro ruční uložení a přiznat, že nebyla publikována.
7. Repo i tento dokument jsou veřejné. **Nikdy nepublikovat kompletní potvrzení Bookingu, PIN, číslo rezervace, přístupové kódy, privátní e-mail, platební data nebo identitu rezervující osoby.**

## 11. Nejbližší další krok

Po inicializaci ověřit při další úpravě aktuální funkcionalitu webu v mobilním a desktopovém prohlížeči (hlavně mapu a černou alternativní trasu), následně pokračovat v plánování nezávazně doplněných aktivit a rozhodnutí mezi dvěma ubytováními na noc **8.–9. května 2027**, až jej uživatel učiní. **Bez nového pokynu neměnit žádné rezervace ani hlavní itinerář.**

---
*Historie PROJECT_STATUS:*  
- **2026-12-16, v1.0:** první inicializace; stav zdrojového kódu a posledního nasazení ověřen proti GitHubu.
- **2026-12-16, v1.1:** doplněna ověřená architektura, nové kořenové soubory AGENTS.md a CHANGELOG.md, stav testování/nasazení a známá omezení; webový zdroj zůstává v4.2.
