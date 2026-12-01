# Plán: dlouhé jméno ve středu vějíře (navrženo 1. 12. 2026)

**Stav (1. 12. 2026):** implementováno ve verzi 0.13.9 – `center_texts()` ve `tools/fan_chart.py`. Proti návrhu:
řádky jednoho jména mají stejnou velikost, roky nejsou větší než jméno, nouzové minimum písma je 20 (jen pro
extrémně dlouhá jména). Ověřeno na ukázce (4 varianty jména, web i plakát) a na skutečném projektu uživatele.

## Context
Ve středu vějíře přetéká dlouhé jméno přes okraj kruhu, např. „Marie Procházková roz. Dvořáková“ zasahuje do
sektorů rodičů a začátek i konec jsou useknuté (viz snímek od uživatele).

Příčina: `tools/fan_chart.py`, ř. 142–145. Střed (generace 0) se kreslí jedním řádkem `<text>` s pevnou velikostí
písma 44 a bez jakékoli kontroly šířky. Kruh má poloměr 240 (`RINGS[0]`), tedy průměr 480. Jméno o 32 znacích
při 44 px tučně zabere zhruba 32 × 0,58 × 44 ≈ 820 px. Ostatní prstence šířku hlídají (`fit()`, zmenšení podle
délky oblouku), střed ne. Totéž platí pro plakát (režim bez `--web`), protože jde o stejný kód.

Cesty v tomto plánu jsou relativní ke `skills/rodokmen/`.

## Návrh
Jméno ve středu zalomit do více řádků. Velikost písma každého řádku přizpůsobit délce tětivy kruhu ve výšce,
kde řádek leží.

1. **Rozdělení na řádky** (nová funkce `center_lines(name)`):
   - Obsahuje-li jméno ` roz. ` (konvence z `reference/data.md`), rozdělit na dva řádky: hlavní jméno
     („Marie Procházková“) a rodné příjmení („roz. Dvořáková“).
   - Jinak jeden řádek. Pokud by se nevešel ani při minimální velikosti, zalomit na mezeře co nejblíž polovině
     (např. dvojí křestní jméno nebo šlechtický přídomek).
2. **Styl řádků:**
   - Hlavní jméno: tučně, světlá barva `#FFF8EE`, velikost max 44, min 28.
   - „roz. …“: normální řez, barva `#F1E3CF` (stejná jako u let), velikost asi 0,8 × hlavního jména,
     aby rodné příjmení bylo vidět, ale nekonkurovalo jménu.
   - Roky: beze změny (34), jen se posunou dolů pod blok jména.
3. **Výpočet velikosti:** blok řádků (jméno, případně „roz.“, roky) se svisle vystředí kolem `CY`. Pro každý
   řádek se spočítá dostupná šířka jako tětiva ve vzdálenosti `|y| + f/2` od středu:
   `2 · sqrt(240² − (|y| + f/2)²) − 40` (40 = okraj). Velikost písma se určí stávající funkcí
   `fit(text, šířka, fmax, fmin)`. Po zmenšení se rozložení jednou přepočítá (výšky řádků se změní).
4. **Příklad ze snímku:**
   ```
      Marie Procházková     ← 44 px tučně, ~410 px (tětiva ~420)
        roz. Dvořáková        ← ~34 px
            * 1950            ← 34 px
   ```
   Krátká jména („Jan Novák“) vypadají stejně jako dosud: jeden řádek 44 px a pod ním roky.
5. **Odkaz a popisek:** `<title>` u odkazu ve středu (ř. 139) i legenda „uprostřed {křestní jméno}“ (ř. 246)
   zůstávají beze změny.

## Zvažované a nepoužité varianty
- **`textLength` / `lengthAdjust`**: deformuje písmena, u diakritiky vypadá špatně.
- **Jen zmenšit písmo na jeden řádek**: vešlo by se při ~24 px, což je ve středu menší než jména rodičů.
  Střed by pak přestal být dominantní.
- **Vlastní zkrácené jméno pro střed v `osoby.py`** (např. klíč `stred`): to je zbytečná práce navíc pro uživatele.
  Lze to doplnit později, pokud by automatické zalomení nestačilo.

## Kroky
1. `tools/fan_chart.py`: funkce `center_lines()` a nové vykreslení generace 0 místo ř. 142–145.
2. Zkouška na ukázce (`template/ukazka`) s dočasně prodlouženým jménem osoby 1. Vyzkoušet tři případy:
   krátké jméno, jméno s „roz.“ a dlouhé jméno bez „roz.“ (např. „Marie Terezie Habsburská-Lotrinská“).
   Ověřit pro web (`--web`) i plakát.
3. Ve skutečném projektu uživatele (`npm run data`, `npm run build`) zkontrolovat vějíř v prohlížeči.
4. Vydání verze 0.13.9 podle CLAUDE.md (plugin.json, VERZE, README, CHANGELOG – „Opravy: dlouhé jméno ve středu
   vějíře se zalomí a zmenší, nepřetéká přes okraj“). Formát dat se nemění, aktualizace projektu stačí běžná.
