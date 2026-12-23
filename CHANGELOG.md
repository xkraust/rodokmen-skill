# Co je nového

Změny ve skillu rodokmen, nejnovější verze nahoře. Každá verze má na GitHubu i
[vydání (Releases)](https://github.com/sarsonj/rodokmen-skill/releases) – kdo chce dostávat upozornění,
dá v repozitáři **Watch → Custom → Releases**.

Projekt založený starší verzí Claude sám nabídne aktualizovat (pozná to podle souboru `VERZE`).

## 0.15.0 – 23. 12. 2026

Sloučení novinek z původního repozitáře (verze 0.12.4–0.13.1): nové archivy a databáze, společná paměť o farách
a knihách, přísnější kontrola dat, rychlejší export webu a zkušební podpora Codexu. Formát dat se nemění.
**Mapa na webu nově ukazuje jen obce, kde osoba sama žila** – kdo chce i fary křtů a sňatků, nastaví ve `web.json`
`"mapa_fary": true`.

**Nové**
- Codex: nainstalujete ho stejnou větou jako v Claude Code („Nainstaluj mi plugin rodokmen z …“) a aktualizujete větou
  „Aktualizuj plugin rodokmen“.
- Codex standardně blokuje internet, takže by nešlo stahovat z archivů. Při zakládání projektu se vás proto zeptá,
  jestli ho smí pro složku rodokmenu povolit (#42, díky xsigik).
- Kontrola verze pozná i skill nainstalovaný v Codexu a poradí, jak ho aktualizovat.
- Claude si pamatuje, do které fary která ves v které době patřila a za které roky jsou její knihy online. Ke knihám si
  píše, kde je rejstřík a na kterém snímku začíná který rok, takže příště otevře rovnou správné místo. Využijí to všechny
  vaše rodokmeny, proto je to mimo projekt, ve složce `.rodokmen_sdilene` ve vašem uživatelském účtu (#293, díky ondrajanak).
- Židovské matriky, kontrolní matriky a familiantské knihy na zayt.org (#291, díky filiptoth94).
- Slovensko: sčítání 1930 na Slovakianě v prohlížeči (#199) a hroby na cintoriny.sk (#117, díky jozefizso).
- Oběti 2. světové války: databáze obětí holocaust.cz (#123), Arolsen Archives (#124) a zemřelí v Mauthausenu (#122).
  Holocaust.cz a Arolsen chtějí souhlas s podmínkami – Claude vám je ukáže, zeptá se a bez vašeho „ano“ nic nestáhne
  (díky srameko).
- Encyklopedie dějin města Brna: adresy, povolání a hroby (#121, díky srameko).
- Jednodušší instalace a aktualizace: stačí o ně požádat Clauda („Nainstaluj mi plugin rodokmen z…“), nebo použít
  jeden příkaz v terminálu (díky Borda).
- Doporučené modely: hlavní Claude Opus 5.6 (staré písmo čte výrazně lépe než Opus 5.5), pro pomocníky Sonnet 5.6.
- Přehled všeho, co jde nastavit (velikost a složka mezipaměti snímků, složka brzdy, cesta k `curl`), je
  v `docs/nastaveni.md` (díky AdamFiser).
- Návod ke sporným čtením: nejdřív je znovu projde silnější model ze snímků na disku, uživateli jde jen zbytek
  (díky ondrejcitek-star); u příjmení se vždy ověřuje první písmeno (ſſ × P, Sl- × K, díky svamberk).
- Nové prameny v návodech: písemnosti vrchnosti, zemské desky a databáze vodních mlýnů (díky mandmi92); FamilySearch
  ve vestavěném prohlížeči a sčítání lidu (díky zdenekhejl); SOA Třeboň čti v přiblížení a při varování
  archivu „Příliš mnoho požadavků“ přestaň (díky elhombreforestal).
- Kontrola dat počítá řádky deníku s ID jako `BA-1` a upozorní na opakovaná ID; návody k předání výzkumu a GEDCOM
  (díky vlapacek). eBadatelna hlásí, že čeká na další pokus (díky vlapacek).
- Kontrola dat (`kontrola.py`) upozorní na prohozené rodiče (jméno ženy na čísle otce a naopak), osobu zapsanou
  dvakrát a předka, který by byl svým vlastním předkem. Strom a vějíř na webu jdou do 14. generace; vějíř se zvětší
  jen tomu, kdo tak vzdálené předky má (díky ochaloup).
- Mapa na webu ukazuje jen obce, kde osoba sama žila; kontrola vypíše všechny předky, kterým se obec určit nepodařilo
  (díky tomas-novak). Kdo chce na mapě i fary křtů a sňatků, nastaví ve `web.json` `"mapa_fary": true` (díky svamberk).
- Export webu je rychlý: po přidání jednoho rámečku se překreslí jen ten snímek, ne stovky velkých skenů (díky kukulich).
- Tabulky generací na stránce Předci mají stejné sloupce, i na mobilu (díky tomaskuthan).
- Hledání v Krameriu zřetelně označí neveřejná díla; jen veřejná ukáže s `--verejna`, i ve vojenské knihovně (`--armada`) (díky dominikvoda, jirihajek a svamberk).
- Trvalé odkazy na snímky AHMP v novém tvaru a převod starých odkazů nástrojem `ahmp_odkaz.py` (díky ondrajanak).

**Opravy**
- Knihy úmrtí jdou do archivu po 75 letech od posledního zápisu, ne po 30 (§ 23 zákona 301/2000 Sb.); 30 let platí jen
  pro vydání jednotlivého zápisu na úřadě. Opraveno v návodech, v README i ve výpisu
  `ged_import.py` (díky jirihajek).
- README správně uvádí, že pražské matriky (AHMP) a ZA Opava jdou jen přes Claude in Chrome.
- Brzda zná limity krajských Krameriů (kramerius.cbvk.cz, kramerius.svkpk.cz); nový projekt ignoruje složky
  `.playwright-mcp/` a `dokumenty/originaly/` (díky jirihajek a vlapacek).
- Překlep ve větě o dotazech na uživatele (díky chrabros).
- Odkaz na snímek ARON otevře správný snímek, ne první (#18, díky dplachetka a ondrajanak); `aron_img.py odkazy --opravit`
  opraví starší odkazy v projektu.
- Snímky na čtení a přepis se stahují v plném rozlišení (#119, díky AdamFiser); když nejde stáhnout celý sken, záloha
  po dlaždicích zůstává poloviční, aby archiv nedostal 4× víc požadavků.
- Roky „* asi 1700“ na webu už nevypadají jako přesný rok a „* asi 1633 – † 1716“ neztratí úmrtí (#297, díky mosladil).
- Úmrtí „před 1740“ se na webu a ve vějíři ukáže celé, dřív z něj zbyl jen otazník (díky tomas-novak).
- Když archiv zastaví stahování, neodejdou už ani dotazy, které zrovna čekaly ve frontě (díky tomas-novak a svamberk).
- Kontrola hledá citlivé údaje i v hypotézách a deníku, které jdou také na web (díky tomas-novak).
- Export GEDCOM nespadne na stromě, kde je stejný předek zapsaný pod dvěma čísly a druhé číslo nemá řádek
  (díky pavelzbornik).
- Zamčená verze Vite 8.3.8 proti kritické zranitelnosti (díky MichalTichy).
- „Co hledáme“ ukáže štítek stavu i s datem v závorce („Otevřené (12. 11. 2026): …“) a nově také hypotézy.
- Projekt v Google Disku (`stavba.py`): rychlý export snímků s rámečky funguje i při sestavení mimo Disk.

**Návody**
- Než Claude otevře první snímek, zjistí, do které fary ves v hledaném roce patřila.
- Co z holocaust.cz a Arolsenu smí na rodinný web: přepis s citací a odkazem ano, kopie karty z Arolsenu ne.
- Těžké písmo může Claude dát přečíst i pomocníkovi na nejsilnějším modelu; jména a čísla ověřuje zvlášť (částečně #119).
- Návod ke sčítání lidu (`scitani.md`) je zkrácený na to, co je u sčítání jinak než u matrik (#255).

**Dobré vědět**
- Hlídač sítě funguje jen v Claude Code. V Codexu brzdí stahování samotné nástroje.

## 0.14.0 – 14. 12. 2026

Sloučení novinek z původního repozitáře (verze 0.12.0–0.12.3): web s přihlášením i na běžném hostingu s Apache,
spolehlivější export do GEDCOM, jednotný zápis faktů, gruntovní knihy z Porta fontium a šetrnější práce s archivy.
Kdo už rodokmen importoval z exportu GEDCOM, ať si v cílovém stromu zkontroluje **místa sňatků, příčiny úmrtí
a nejbližší příbuzné bez roků** – nový export je tam sám neopraví.

**Nové**
- Web na vlastním hostingu s Apache (webhosting přes FTP/SFTP, NAS Synology Web Station): `npm run pripravit-apache`
  sestaví web i s přihlašovací bránou `.htaccess` (rodinná otázka jako na Cloudflare). Když hosting `.htaccess`
  nepodporuje, vrátí chybu, ne otevřený web; `npm run overit -- --url …` po nahrání ověří, že brána funguje.
  Dřív byl web nahraný přes FTP otevřený komukoli.
- Hlídač sítě (volitelný) nově zamítne i čtení webu archivu přes WebFetch – šlo mimo brzdu. Jiné weby (Wikipedie,
  mapy) pustí.
- Jednotný tvar faktů `značka datum místo, doplněk` – doplněk vždy za čárkou: u sňatku partner
  (`× 1919 Ústí nad Orlicí, Josefa Pokorná`), u úmrtí příčina výslovně s „příčina:“ (`† 1850 Holice, příčina: cholera`).
  Stejný zápis se ukazuje na webu. Ukázkový projekt je v novém tvaru.
- `kontrola.py` vypíše starší zápisy bez čárky s navrženou opravou a sňatky s místem, které není v `mista.json`;
  Claude je opraví v datech, u nejasných se zeptá. Příčinu úmrtí z posledních ~100 let hlásí jako citlivou (na web
  jen se souhlasem).
- Export nehádá: sňatek, u kterého nejde poznat, kde končí obec, vyváží bez místa (text v poznámce); příčinu úmrtí
  vyplní jen u „příčina: …“, ostatní doplňky jsou poznámky. Obojí na konci vypíše, aby je Claude v datech opravil.
- Gruntovní (pozemkové) knihy a urbáře SOA Plzeň a okresních archivů kraje (Klatovy, Domažlice, Tachov…) na Porta
  fontium stahuje Claude nástrojem `portafontium.py` v plném rozlišení, stejně jako matriky – stačí adresa knihy
  z prohlížeče. Nečte je tak ze zmenšeného snímku okna, kde se písmo slévá.

**Opravy**
- Export GEDCOM:
  - Jméno partnera se z místa odebere i tehdy, když je ve faktu jen křestní jméno nebo jiný tvar („Dorota“ ~ „Dorothea“,
    „Novák“ ~ „Nováková“); sňatek se pak i správně přiřadí rodině – dřív zůstal jen poznámkou u osoby.
  - Osoba bez jakéhokoli roku: rok narození se odhadne podle potomků; výchozí osoba, rodiče a prarodiče bez roků
    jsou chránění, stejně jako „† ?“ u člověka narozeného nedávno. U nedávno zemřelých se nevyváží ani poznámka
    v závorce u úmrtí (mohla v ní být příčina).
  - Data: měsíce slovy (`14. února 1890`), nejisté čtení (`21. (?) 11. 1837`, `1720?`, `1913(?)`), rozmezí `1890–1895`,
    `před 1785;`; věk za datem (`† 1972, 84 let`) se k datu nepřilepí; neexistující den (`31. 9.`) zůstane jako text
    a export ho vypíše.
  - Číslo domu i ve tvaru `č. 23` a `čp. 5/57` jde do adresy; `Praha-Podskalí` je místo „Podskalí, Praha“; víceslovné
    obce („Horní Branná“, „Nový Hradec Králové“) už nenechávají zbytky názvu v poznámkách.
- Import stromu (`ged_import.py`) zapisuje do faktů jen obec (okres a stát doplní `mista.json`) a partnera za čárkou;
  okres a stát ze starších importů export pozná a nedá je do poznámky ani do příčiny úmrtí (částečně #143).

**Návody**
- Prohlížeč: mezi stránkami archivu aspoň 10 s, výslovným krokem čekání (v Claude in Chrome i v Playwrightu), stránky
  s náhledy jen výjimečně, žádní pomocníci v prohlížeči.
- MZA: počítat jen s 10–15 snímky denně (limit je na IP adresu), 15 s mezi snímky; po blokaci aspoň den pauza
  a nikdy jiná síť, VPN ani mobilní data – to platí obecně pro všechny archivy.
- SOA Třeboň: nové podmínky použití a postup, jak s nimi pracovat; FamilySearch jako jiná cesta ke knihám Třeboně;
  fara malé obce v „Historické údaje“; oprava souřadnic přiblížení v Claude in Chrome (#258).
- `data.md` a šablona `osoby.py`: tvar faktů s čárkou a „příčina:“. Před exportem do GEDCOM spustit kontrolu, opravit
  tvar faktů a projít výpisy exportu (sňatky bez místa, úmrtí bez „příčina:“).
- Když se zápis nedaří přečíst (hodně „[…]“, nečtená jména a obce), Claude nejdřív zjistí příčinu – rozlišení
  snímku, kontrast, písmo, chybějící kontext – a zkusí ji odstranit: čte po výřezech, snímek okna prohlížeče
  dělá až po přiblížení, vybledlé písmo s kontrastem. Když to ani tak nejde, napíše, co přečetl, proč zbytek ne
  a co pomůže (plné rozlišení, obec, hledané jméno) – platí i pro jediný obrázek poslaný k přečtení (částečně #119).
- Husté písmo gruntovních knih 18. století (hnědý inkoust na šedém papíře) čte Claude z úzkých pruhů po 3–4 řádcích
  v šedé se zvýšeným kontrastem; na zkušebním zápisu z Kolince (1779) to zvedlo přečtený text z poloviny na dvě
  třetiny (částečně #119).

## 0.13.12 – 1. 12. 2026

Převzato z návrhu na původním repozitáři (sarsonj/rodokmen-skill PR #238, autor arcao).

**Nové**
- Web: stránka **Jména** (`/jmena/`) – která křestní jména se v rodokmenu dědí. U každého jména je počet osob a rozpad
  po rodech, rozkliknutím se ukážou konkrétní lidé. Žijící osoby se nepočítají.
- Web: stránka **Kalendář** (`/kalendar/`) – kdo z předků se v který den narodil, byl pokřtěn, oženil se nebo zemřel,
  bez ohledu na rok. Jen události s přesně známým dnem a měsícem (z faktů `* 3. 5. 1921`, `× …`, `† …` v `data/osoby.py`);
  žijící osoby a svatby s nimi se v kalendáři nezobrazí.

## 0.13.11 – 1. 12. 2026

**Nové**
- Poznámka na stránce osoby má každou větu na novém řádku, dlouhé poznámky se lépe čtou. Zkratky jako „č. 44“,
  „roz. Nová“, „Hor. Bříza“ nebo data „10. 6. 1922“ větu nerozdělí.

## 0.13.10 – 1. 12. 2026

**Opravy**
- Výzkumný deník na webu se vejde na šířku stránky: dlouhé názvy souborů a odkazy bez mezer se zalomí a tabulka
  už neutíká za pravý okraj (poslední sloupce byly useknuté). Číslo a datum zůstávají na jednom řádku.

## 0.13.9 – 1. 12. 2026

**Opravy**
- Dlouhé jméno ve středu vějíře už nepřetéká přes okraj kruhu: rodné příjmení („roz. …“) se zalomí na vlastní
  řádek, příliš dlouhé jméno se rozdělí na dva řádky a písmo se zmenší podle místa v kruhu.

## 0.13.8 – 26. 11. 2026

**Návody**
- Kramerius (vojenská knihovna i NK ČR) ignoruje háčky a čárky – návod už neradí hledat příjmení zvlášť bez háčků,
  což jen zdvojovalo počet dotazů.

## 0.13.7 – 26. 11. 2026

Hledání vojáků z 1. světové války ve vojenské digitální knihovně.

**Nové**
- `kramerius.py --armada` hledá v digitální knihovně Ministerstva obrany (seznamy ztrát, vojenské matriky).
- U každého nálezu je odkaz do prohlížeče; `--text` vypíše celý text stránky a `--snimek` stáhne snímek (obojí i pro
  Národní knihovnu).

**Opravy**
- `kramerius.py`: dotaz s `OR` vrací jen stránky; neveřejné nebo chybějící dílo ohlásí srozumitelně.

**Návody**
- Nový oddíl o vojenské knihovně v `portaly.md`: co v ní je, jak hledat a na co si dát pozor.

## 0.13.6 – 26. 11. 2026

**Opravy**
- Rozdílový export do GEDCOM (`--rozdil`) čísluje fotky nad čísly, která už má strom z Family Tree Builderu.
  Shodné číslo mohlo způsobit, že se portrét v okénku osoby neukázal nebo ukázal cizí fotku.

## 0.13.5 – 26. 11. 2026

**Opravy**
- `portafontium.py domy` u prvního domu sčítací sady nevynechá jeho číslo popisné a `svazek` ho uvede v názvu.
- Sčítání lidu: návod k ZA Opava odpovídá pravidlům z 0.11.0 (Claude in Chrome, podmínky archivu); u AHMP je uvedeno,
  že v novém katalogu sčítání ověřené není.
- Ukázkový zápis ze sčítání už nehlásí chybějící odkaz na snímek.

**Návody**
- Příklady a testovací data v návodech a plánech jsou nahrazené smyšlenými nebo neutrálními.

## 0.13.4 – 25. 11. 2026

Projekt v Google Disku (OneDrive, Dropboxu, iCloudu) se staví mimo synchronizovanou složku.

**Nové**
- `tools/stavba.py` – místo `cd web && npm …` spusť `python3 -I tools/stavba.py …` (např. `run nahled`,
  `run nasadit-cloudflare`). Leží-li projekt v cloudu, zrcadlí ho do `~/projekt-rodokmen/<projekt>/stavba/`
  a web staví tam, takže `node_modules`, `dist` a generované soubory na Disk nejdou. Funguje na každém počítači
  (cesta z domovské složky); mimo cloud spustí příkaz přímo ve `web/`.
- `stavba.py --kde` / `--uklid` najde a z Disku odstraní build složky a odkazy ve `web/` (obsah přesune do zrcadla).

**Návody**
- Odkazy (junction, symlink) z `web/` mimo Disk nepomáhají: Disk Google je neumí přeskočit, hlásí „Přístup byl
  odepřen“ a složku projektu označí červeným křížkem (`reference/web.md` → Projekt v synchronizované složce).

## 0.13.3 – 25. 11. 2026

Opravy pro Windows a testy brzdy.

**Opravy**
- `npm run overit` na Windows už nespadne s hláškou „Assertion failed … async.c“ (třeba když web vrátí 404) a skončí
  se správným kódem.
- Brzda u `slusne.py curl` s vlastním `-w` pozná 429 a zastaví web, i když je curl spuštěný přes `.cmd`/`.bat`.
- Testy brzdy počítají s tím, že ZA Opava je pro skripty úplně zavřená (od 0.11.0), a podvržený curl v testech funguje
  i ve složce s diakritikou (např. `C:\Users\Tomáš`).

## 0.13.2 – 25. 11. 2026

Sloučení novinek z původního repozitáře (verze 0.11.1): drobné opravy nástrojů a nový pomocník pro skok na folio v knize.

**Nové**
- `folio.py` – ze 2–3 dvojic snímek=folio, které už v knize znáš, odhadne snímek pro hledané folio nebo stranu
  (`--pagina`); zvládne i knihy, kde se posun mezi foliem a snímkem mění oddíl od oddílu (knihy po vsích, vlepené listy).

**Opravy**
- `vyrez.py` odmítne vstup, který je zároveň jeho výstupem (`zdroje/<klíč>.jpg`) – dřív ho přepsal výřezem a další
  oprava ořezávala už oříznutý obrázek.
- `mista.py` při chybě geokodéru (HTTP 5xx, 629, výpadek sítě) jednou počká a zkusí to znovu; když to nepomůže, uloží
  místa dohledaná do té doby a skončí jednou srozumitelnou větou místo výpisu chyby. Malou osadu, kterou OpenStreetMap
  nenajde, přidá `mista.py pridej "Název" --souradnice 49.6512,15.2031`.

**Návody**
- Upřesňující úpravy v `portaly.md` a `matriky.md`.

## 0.13.1 – 24. 11. 2026

Sloučení novinek z původního repozitáře (verze 0.11.0): nový postup pro **ZA Opava a AHMP Praha**, které nástroje
ani Playwright nepouštějí – čtení v Claude in Chrome, celý snímek z mezipaměti prohlížeče. Export GEDCOM zůstává
ve verzi tohoto forku (0.13.0).

**Nové**
- `cache.py z-chromu` složí celý snímek ZA Opava nebo AHMP z dlaždic, které si prohlížeč snímků sám načetl do
  mezipaměti Chromu – archiv nedostane žádný dotaz navíc.

**Opravy**
- Brzda už nezastaví Českou digitální knihovnu (`api.ceskadigitalniknihovna.cz`) kvůli 403 u neveřejného díla.
- `ahmp_scan.py` a `ahmp_search.sh` po sobě mažou dočasné složky – v `/tmp` jich dřív zůstávaly tisíce (#220).
- `napady.py` už nebere datum zdroje v závorce za datum události („dožil se 131 let“).
- Hlídač sítě pozná i `python3.11` a podobné.
- `policie_prihlasky.py` najde i karty s příponou `.JPG`.

**Návody**
- **ZA Opava:** jen v Claude in Chrome (Playwright od listopadu ochrana proti robotům nepustí). Čtení ze snímku
  obrazovky přiblíženého zápisu, celý snímek volitelně z mezipaměti prohlížeče. Tlačítko „Uložit obrázek“
  v badatelně nefunguje (chyba na straně archivu).
- **AHMP Praha:** starý katalog katalog.ahmp.cz archiv 30. 11. 2026 ukončuje – do té doby fungují nástroje, pak nový
  Archivní katalog digi.ahmp.cz jen v Claude in Chrome (stejný postup jako ZA Opava).

## 0.13.0 – 24. 11. 2026

Začátek sloučení rodokmenu se stromem na MyHeritage: osoby si pamatují, kdo jsou v původním stromu.

**Nové**
- Kostra osob z importu stromu (`ged_import.py --osoby`) má u každé osoby ID z původního stromu (`ged`, `uid`).
- `ged_import.py <strom.ged> "Výchozí osoba" --ged-id` doplní tuto vazbu do projektu, který strom importoval dřív:
  porovná jméno (i příjmení po sňatku) a rok narození, vypíše shody a neshody, s `--zapsat` shody zapíše.
- Rozdílový export pro vlastní strom na MyHeritage: `ged_export.py --rozdil dokumenty/strom.ged --slozka` vyrobí
  jen nové osoby a „kotvy“ (osoby ze stromu, ke kterým se nové připojují) a přehled `pracovni/rozdil_zmeny.md`
  s postupem pro Family Tree Builder: import „Merge into project“, spojení kotev v Kontrole duplicit, Sync. Přehled
  upozorní na místa, kde strom už má jiného předka, a na rozpory dat. `--se-zmenenymi` přidá i osoby s novými
  zápisy a obrázky. U každé kotvy uvede dvojici ID ve Family Tree Builderu ke spojení.

**Opravy**
- Lidé zemřelí v posledních 30 letech jsou v exportu „Chráněná osoba“ místo zavádějícího „Žijící osoba“.
- `zapis.py ged <číslo> <@I…@> [<uid>]` zapíše vazbu jedné osobě; `kontrola.py` hlídá tvar a duplicity a vypíše
  osoby bez vazby (nově zjištěné předky).

## 0.12.6 – 24. 11. 2026

**Opravy**
- Export s `ged_export.py --slozka`: Family Tree Builder po verzi 0.12.5 nenačetl výřezy zápisů a fotky (jen portrét
  v okénku osoby). Každý obrázek má teď číslo fotky a velikost jako v exportu z Family Tree Builderu.

**Návody**
- Po importu do Family Tree Builderu program restartujte – fotky a výřezy jsou vidět až potom.

## 0.12.5 – 24. 11. 2026

**Nové**
- Export s `ged_export.py --slozka` bere obrázky v plném rozlišení (`zdroje/`, jako detail na webu po kliknutí); kde
  plné rozlišení není, použije běžný výřez. Ve Family Tree Builderu a po Sync na MyHeritage jsou zápisy čitelné
  stejně jako na webu.
- Portrét je s `--slozka` i „osobní fotkou“ osoby, takže ho Family Tree Builder (a po Sync MyHeritage) ukáže přímo
  v okénku osoby ve stromu – zapsáno stejně jako v exportu z Family Tree Builderu.

## 0.12.4 – 24. 11. 2026

**Opravy**
- Export s `ged_export.py --slozka` zapisuje `rodokmen.ged` v UTF-8 se značkou BOM a s konci řádků Windows (jako export
  z MyHeritage). Bez ní Family Tree Builder špatně přečetl cestu k obrázkům s diakritikou (např. „Můj disk“) a místo
  fotek a výřezů ukázal „Failed to Load Image“.

## 0.12.3 – 24. 11. 2026

**Opravy**
- Export s `ged_export.py --slozka` zapisuje cesty k obrázkům celé (absolutní). Family Tree Builder relativní cesty
  nenačte – u osob pak místo fotek a výřezů zápisů ukázal jen „Failed to Load Image“. Složku s exportem před importem
  nepřesouvejte; po přesunu export zopakujte.
- Výřezy zápisů z matrik jsou s `--slozka` i přímo u osoby (jako její fotky, výřez sňatku u obou manželů). Family Tree
  Builder obrázky připojené k citaci při importu zahodí, takže výřezy u osob chyběly.
- S `--slozka` je každý zápis z matriky vlastní zdroj („Křest Jana Nováka (1888), Holice 16, …, snímek 35“)
  s výřezem ve „Zdrojích fotografií“ – Family Tree Builder umí obrázek dát ke zdroji, ne k citaci.

## 0.12.2 – 23. 11. 2026

**Nové**
- `ged_export.py --slozka` zapíše export rovnou rozbalený (`pracovni/rodokmen/` s `rodokmen.ged` a `media/`), připravený
  k importu ve Family Tree Builderu nebo Gramps – ZIP se nemusí rozbalovat. `--prepsat` v ní nahradí jen předchozí
  export, složku s jinými soubory nepřepíše.
- `ged_export.py --cp-v-miste` zapíše číslo popisné i do místa události („Holice čp. 112, okres Pardubice, …“), aby
  ho bylo vidět v MyHeritage – ten adresu u narození, sňatku a úmrtí nezobrazí.

## 0.12.1 – 23. 11. 2026

**Návody**
- Export GEDCOM do MyHeritage: web MyHeritage přijímá jen `.ged` (ZIP odmítne) a obrázky z GEDCOM nenačte. Strom
  i s výřezy zápisů a fotkami se do MyHeritage dostane přes program Family Tree Builder: ZIP rozbalit, importovat
  `rodokmen.ged` a pak Sync. `ged_export.py` tento postup vypíše na konci exportu.

## 0.12.0 – 23. 11. 2026

Hlavní novinka: **export rodokmenu do GEDCOM.** Rodokmen jde přenést do Gramps, MyHeritage a dalších rodokmenových
programů – i s výřezy zápisů z matrik, rodinnými fotkami a portréty.

**Nové**
- `ged_export.py` vyrobí `pracovni/rodokmen.zip` (GEDCOM 5.5.1 a složka s obrázky); `--bez-obrazku` jen samotný `.ged`,
  `--plne-rozliseni` přidá výřezy v plném rozlišení, `--koren 3` vyexportuje jen jednu větev (např. maminčinu stranu)
  jako samostatný strom (`pracovni/rodokmen_koren3.zip`). Existující export se nepřepíše bez `--prepsat`
  a do složky webu se nezapíše.
- Claude se před exportem zeptá, jestli do něj zahrnout i žijící osoby (výchozí ne).
- Data, obce (s plným názvem a souřadnicemi z mapy), čísla domů, sňatky v rodinách a citace zápisů u správných událostí:
  křest syna, ve kterém je zapsaný otec, se u otce cituje jako zápis, ne jako jeho narození.
- Žijící a nedávno zemřelí jsou v exportu jen jako „Žijící osoba“, bez údajů a fotek. Na konci souhrn, co v exportu je
  a co vynechal.

**Opravy**
- `ged_import.py` jde použít i z jiných nástrojů (nápověda a nastavení výstupu jsou až při spuštění).

## 0.11.2 – 18. 11. 2026

Sloučení novinek z původního repozitáře (verze 0.10.1 a 0.10.2, popis níže) se sčítáním lidu a portréty z tohoto forku.

**Opravy**
- Export webu přeskočí chybně zapsanou položku `ISSUES` a dál bere dokumenty a portréty podle evidence forku.

## 0.11.1 – 12. 11. 2026

Hlavní novinka: **sčítání lidu 1857–1921.** Sčítací arch ukáže celou domácnost v domě – kdo s kým bydlel, data
a místa narození, domovskou obec. Pomůže hlavně u narození po roce 1910, jejichž matriky ještě nejsou v archivu.

**Nové**
- `portafontium.py scitani "<obec>" "<soudní okres>"` najde sčítání obce v západních Čechách po letech (i osadu vedenou
  pod jinou obcí), `domy <id>` vypíše čísla popisná a tentýž dům v jiných letech; `snimek`, `link` a `svazek`
  fungují i pro dům ze sčítání.
- Ukázkový projekt má zápis ze sčítání 1921 (filtr „sčítání lidu“ na stránce zápisů).

**Opravy**
- Úvodní stránka webu se znovu sestaví (chyběl import stromu pro mobil po sloučení verze 0.10.0).

**Návody**
- Nový `reference/scitani.md`: kdy sčítání použít, ročníky, uspořádání sady, portály po krajích (Porta fontium, MZA,
  Třeboň, Litoměřice, Opava, ARON, FamilySearch), pasti (soudní okres, osady, data z paměti) a vzor přepisu archu 1921.
- SOA Litoměřice: sčítací operáty v Digitální badatelně (ikona Operáty), snímky stahuje `soal_zoomify.py`.
- ZA Opava: sčítání v Digitální badatelně (ikona Sčítání), snímky jen v prohlížeči.
- SOA Praha: sčítací operáty mezi archiváliemi eBadatelny (typ Sčítací operáty); MZA Brno ověřeno.
- FamilySearch: 4,9 milionu snímků sčítání z celé ČR, procházení po okresech a obcích.
- ARON a AHMP sčítání online nemají – návod odkazuje na FamilySearch a pražské policejní přihlášky.
- SOA Třeboň: sčítání v prohlížeči a hledání osoby ve jmenných rejstřících sčítání napříč celým archivem (s číslem
  popisným a snímkem).
- Odkazy na sčítání v `SKILL.md`, `metodika.md` (milníky, mrtvé body), `portaly.md`, `matriky.md` a `data.md`.

## 0.10.2 – 16. 11. 2026

Opravná verze: bezpečnější založení a aktualizace projektu, správný požadavek na Node a pravidla, aby chybné „není
tam“ od pomocníka neschovalo předka.

**Opravy**
- Založení a aktualizace projektu už nemůžou zapsat mimo projekt, když je `.claude/` nebo `.skill_verze` symbolický
  odkaz jinam (#193). Komentář v hlídači sítě, který skener Hermes Agent mylně bral jako nebezpečný kód, je
  přeformulovaný.
- Web potřebuje Node 22.12 nebo novější (Astro 7) – návod chtěl jen Node 20 a s ním web nešel sestavit. `npm run data`
  teď starší Node hned srozumitelně ohlásí.
- `kontrola.py` upozorní na hypotézu (`HYPOTEZY`) zapsanou jinak než `dict(…)` – export webu na ní padal.
- Brzda už nezastaví celý Kramerius na hodiny kvůli HTTP 403 u neveřejného díla (OCR, stránky, obrázky) – to není
  blokace, dílo jen není volně dostupné.

**Návody**
- Záporný výsledek pomocníka („prošel jsem snímky 20–60, není tam“) Claude přijme jen s dokladem – první a poslední
  jméno a data z každého snímku, čtené ve zvětšení – a v deníku rozliší úsek prošlý s dokladem a jen orientačně.
  Chybné „není“ dřív mohlo předka schovat natrvalo.

## 0.10.1 – 13. 11. 2026

Hlavní změna: **ZA Opava a SOA Praha omezily automatizovaný přístup.** ZA Opava od listopadu nepouští nástroje ani
k obrázkům a na úvodní stránce upozorňuje na limity provozu. SOA Praha oznámila „automatizovaná bezpečnostní opatření
a limity“ v eBadatelně. Obě badatelny dál fungují v prohlížeči tempem člověka – ověřil jsem to 13. 11. – a návody
podle toho upravil. U Opavy je nově doporučený prohlížeč Playwright, protože jen v něm jde uložit celý snímek.

**Nové**
- ZA Opava: celý snímek přes Playwright. Prohlížeč snímků stránku sám přiblíží a projde, úryvek z dlaždic, které
  přitom načetl, složí celý snímek – archiv nedostane žádný dotaz navíc a snímek se dál čte z disku. Uloží se do
  sdílené mezipaměti, takže se stejný snímek podruhé neotvírá (#191).
- `zapis.py --prepsat` nahradí položku celou, i když náhrada některá pole nemá.

**Opravy**
- ZA Opava: `soal_zoomify.py` pro Opavu skončí srozumitelnou hláškou s náhradním postupem a brzda skripty na archiv
  zastaví – dřív končil výpisem chyby na HTTP 404 a návod ho pořád doporučoval (#191). Pro SOA Litoměřice nástroj
  funguje dál.
- Lokální web: `npm run nahled` už nehlásí „Another astro preview server is already running“, když běží náhled, který
  pustil Claude (#186).
- `zapis.py` už tiše nepřepíše existující položku kratší verzí – když by se ztratila pole (třeba podrobný seznam obcí
  svazku), nic nezmění a vypíše je.
- `kontrola.py` nově upozorní na překlad uložený pod jiným klíčem než `cs` (na webu se nezobrazil), na rodinný
  dokument bez výřezu (na webu chyběl) a na chybně zapsanou položku `ISSUES`, na které spadl export webu.
- `napady.py` nebere „† před 6/1919“ jako úmrtí v roce 1919 – už nevymýšlí španělskou chřipku ani dlouhověkost.
- `ramecek.py` bez výřezu nespadne a nic nezapíše; `anno_snap.py` srozumitelně ohlásí, že dotaz v čísle novin nemá shodu.
- Kontrola nové verze najde skill nainstalovaný k účtu v aplikaci Claude desktop i z kopie v projektu.

**Návody**
- SOA Praha: co dělat, když eBadatelna omezí i prohlížeč – skončit a čtení předat uživateli (#190).
- ZA Opava: denní limit asi 50 snímků (po prvním odmítnutí ten den skončit), „Server Exception“ hned po CAPTCHA
  limit není, žádné `fetch` na stránce. Matriky ZA Opava a pozemkové knihy Opavy a Olomouce jsou i na FamilySearch
  v plném rozlišení – jak svazky spárovat a proč nikdy nepočítat s odhadnutým posunem snímků.

## 0.10.0 – 10. 11. 2026

Hlavní novinka: **přepracované návody.** SKILL.md, který Claude čte v každém sezení, je o třetinu kratší – podrobnosti
k instalaci a importu stromu jsou v samostatných návodech, které čte, až je potřebuje. Anglickou metodickou příručku
nahradila česká `metodika.md`: spojování záznamů, ztotožnění osob, co dělat, když se hledání zasekne, a prameny
na Slovensku, v Rakousku, Polsku, Německu a Maďarsku. Pravidla, na kterých stojí kvalita, zůstala beze změny.

**Nové**
- Dva rodokmeny na jednom účtu Cloudflare: název webu jde nastavit v `web.json` (`cloudflare.web`, výchozí zůstává
  „rodokmen“). Nasazení nově nepřepíše web jiného projektu – když na účtu web stejného jména už je, zastaví se a poradí.
- Úvodní stránka webu na mobilu ukazuje jen vějíř (dřív vějíř i rodokmen pod sebou).
- Vějíř: přibližování kolečkem je úměrné posunu, takže na touchpadu notebooku už neskáče (#165).
- `zapis.py odkaz` přidá k osobě v `osoby.py` odkaz na zápis bez rizika rozbitých uvozovek.
- Staré mapy z archivu ČÚZK: návod na ostrý výřez vsi z indikační skici ve vysokém rozlišení.

**Opravy**
- Windows: zápis dat přes vstup (`zapis.py … -`) už tiše nerozbíjí češtinu; nasazení na Cloudflare funguje i ze složky
  s mezerou v cestě a kontrola soukromí webu na Netlify konečně proběhne. Prosím o zpětnou vazbu, na Windows jsem to
  zkoušel jen nepřímo.
- Brzda proti zablokování archivem chytí i adresu bez `https://`, víc adres nebo rozsah `[1-200]` v jednom `curl`
  a vlastní výpis stavového kódu – dřív tudy mohly odejít dávky dotazů a odmítnutí archivu nezastavilo další.
- ZA Opava: snímky se stahují pomaleji a při odmítnutí se nástroj zastaví místo opakování – po několika snímcích
  rychle za sebou archiv blokoval.
- Hlídač sítě nezamítá nevinné příkazy (text v uvozovkách v commitu nebo poznámce, `grep` vedle Pythonu).
- Export webu nespadne na zástupné osobě bez jména, na opakovaném předkovi odkazujícím na neznámou osobu, na dokumentu
  bez popisu ani na číselné odpovědi na přihlašovací otázku; dva rody stejného jména se na webu objeví oba.
- Import rodinného stromu (GEDCOM) zvládne soubory v UTF-16 a sdílené poznámky a nezasekne se na chybě ve stromu.
- `mista.py pridej` s novým dotazem obec znovu vyhledá – oprava stejnojmenné obce na mapě (#167).
- Matricula: prošlý odkaz už neuloží chybovou stránku jako snímek.
- Soubory dat s neviditelnou značkou BOM z Windows (Poznámkový blok, PowerShell) už nástroje neshodí.
- Nástroje na `--help` a bez argumentů vypíšou nápovědu místo pádu (#157).

**Návody**
- Matriční úřad: zápis starší 100 / 75 / 30 let vydá komukoli i ze svazku, který je ještě na úřadě; mladší jen rodina
  (§ 25b zákona o matrikách). Na Slovensku platí jiná pravidla (#150).
- Pozemkové knihy jsou online i u SOA Třeboň a ZA Opava; doplněný slovníček latinských a německých výrazů.
- Starší projekt se zapnutým hlídačem sítě se o nové verzi dozví i tehdy, když hlídač kontrolu zamítne.

Děkuji všem za podrobné poznámky z praxe a za hotové návrhy oprav.

## 0.9.4 – 9. 11. 2026

**Nové**
- Úvodní stránka webu má nové pořadí: po zajímavostech následuje rodokmen (vějíř, na mobilu strom), pak rody
  a mapa je na konci.

**Opravy**
- Úvodní fotka se už neořezává do pruhu 2 : 1 – fotky na výšku i čtvercové portréty se ukážou celé (nejvýš 420 px
  vysoké, na mobilu 60 % výšky okna), vycentrované vedle textu.

**Návody**
- `reference/web.md` popisuje pořadí úvodní stránky a radí ořezat okraje úvodní fotky už ve `vyrez.py`.

## 0.9.3 – 8. 11. 2026

**Nové**
- Portrét osoby vedle jména a událostí, na mobilu pod údaji. Fotografie s `portrét` nebo `portret` v názvu
  (bez ohledu na velikost písmen) se zobrazí jako portrét a nebude v galeriích dokumentů.
- Při prohlížení rodinných fotografií asistent nabídne vhodný snímek jako portrét. Po souhlasu oznámí nový
  název webové kopie, zachová originál a zaznamená rozhodnutí.
- `zapis.py dokumenty <klíč> --prejmenovat <nový_klíč>` přejmenuje evidovaný obrázek i jeho odkazy,
  kontroluje kolize a při chybě vrací změny. `--nahled` ukáže změny bez zápisu.

**Opravy**
- Odstraněny ponechané značky konfliktů po sloučení upstreamu; sjednoceny údaje o verzi a zachována historie forku.

## 0.9.2 – 7. 11. 2026

**Opravy**
- Kontrola nové verze z 0.9.1 u některých lidí neproběhla: hlídač sítě ji zablokoval (teď pustí skript, který se ptá
  jen GitHubu) a kopie nástroje v projektu nenašla nainstalovaný skill (teď ho najde, a když ne, netvrdí „aktuální“).
  U ručně nakopírovaného skillu radí stáhnout novou verzi z GitHubu místo příkazů pro plugin (#136).
- Windows: hlídač sítě se po aktualizaci projektu nemusel spustit – v nastavení byl jen příkaz `python`, který
  v prostředí Claude Code může vést na nefunkční zástupce z Microsoft Store. Teď je tam vždy plná cesta k Pythonu.
- `npm install` ve `web/` už nehlásí závažnou zranitelnost (knihovna `undici`, používá ji jen sestavení webu).

**Návody**
- MZA Brno: snímky přes Playwright, ne vestavěný prohlížeč Claude desktop (dostává 403 i po pauze). Bílý snímek
  s chybou 403 je blokace, ne pomalé načítání – Claude přestane a řekne to (#147).

Děkuji všem za rychlá hlášení e-mailem i na GitHubu.

## 0.9.1 – 6. 11. 2026

**Nové**
- Kontrola nové verze i proti GitHubu: Claude na začátku konverzace zjistí, jestli nevyšla novější verze, než je
  nainstalovaná (nejvýš jednou denně), a poradí, jak skill aktualizovat. Dřív to poznal, jen když se kopie skillu
  aktualizovala sama, a to se u některých instalací děje se zpožděním hodin až dnů (#98).

**Opravy**
- Aktualizace projektu odmítne starší kopii skillu, než ze které projekt vznikl – projekt se tak nevrátí ke staré verzi.

## 0.9.0 – 6. 11. 2026

Hlavní novinka: **rodinný web se nově zveřejňuje na Cloudflare.** Nasazování i přenos jsou zdarma bez limitu,
takže web jde aktualizovat kdykoli (bezplatný Netlify vystačí jen na zhruba 20 nasazení měsíčně).

**Nové**
- **Zveřejnění na Cloudflare (výchozí).** Uživatel si jen založí účet a v prohlížeči klikne na „Allow“, zbytek
  udělá Claude: navrhne adresu podle rodu (`https://rodokmen.novakovi.workers.dev`), předem ověří, že je volná,
  a web nasadí příkazem `npm run nasadit-cloudflare`. Rodinná otázka chrání stránky i fotky, kontrola po nasazení
  počká, až se nová adresa rozšíří, a ověří, že web bez přihlášení ukáže otázku (#50, #67).
- Kdo má web na Netlify, nic měnit nemusí – `npm run nasadit` funguje dál. Claude teď ale po zveřejnění nenasazuje
  po každém kole, jen na pokyn nebo jednou na konci sezení, a hlášku „Forbidden“ vysvětlí jako vyčerpané kredity (#54).

**Opravy**
- Vlastní server (Docker, CapRover): nginx kvůli přihlašovací otázce vůbec nenastartoval (chyba 502), u otevřeného
  webu padal na dvojí `default`. Image je nově `nginx:stable-alpine` (#56, #61).
- Odpověď na přihlašovací otázku jen z azbuky nebo symbolů: nasazení teď řekne proč, místo „není odpověď“.
- Hlavička `SKILL.md` je platný YAML – hlásil ji jako chybnou GitHub i GitHub Copilot (#131).
- Indikační skici stabilního katastru: v budově je červeně číslo popisné a černě číslo stavební parcely, ne
  naopak (#132).

**Návody**
- Vlastní server: úklid starého image po přestavbě, příprava webu bez Node.js, přihlášení jen přes https,
  za reverse proxy subdoména místo podadresáře.

Děkuji všem, kdo poslali poznámky a opravy – hlavně za zkušenosti s Cloudflare a Dockerem.

## 0.8.2 – 5. 11. 2026

**Opravy**
- SOA Plzeň (Porta fontium): nástroje se ptají nejvýš jednou za 10 sekund, jak archiv žádá ve svém robots.txt.
  Stahování je pomalejší, hlavně mapa knihy (#129).

## 0.8.1 – 5. 11. 2026

V dnešním vydání jsem se zaměřil na nejčastěji hlášené problémy a vylepšení.

**Nové**
- Porta fontium: `portafontium.py obec "<obec>"` vypíše všechny knihy obce seskupené podle fary a seřazené podle let.
  Je z toho vidět i přechod obce mezi farami a stejnojmenné obce jiných far.
- FamilySearch: snímek z přihlášeného prohlížeče (Playwright) jde uložit do mezipaměti a do projektu v plném
  rozlišení (`cache.py uloz`) a dál normálně vyříznout. Nový postup pro **Slovensko**: najít faru v katalogu,
  zjistit, do kdy jsou knihy natočené (často jen do 1895), a jak pracovat s neúplným indexem.
- Vybledlé snímky: `vyrez.py` a `overit.py` mají přepínač `--kontrast`. Bledá stránka se už nemá prohlásit za prázdnou.
- Vojáci 1. světové války: `anno.py --ztraty` hledá jen v rakouských seznamech ztrát (pluk, domovská obec, ročník,
  raněn/zajat/padl).
- Netlify: po `npm run nasadit` se web sám otevře bez přihlášení a pozná, jestli ho místo rodinné otázky chrání
  přihlášení k Netlify (ochrana týmu u nových webů). Vypíše, jak ji vypnout. Ručně `npm run overit`.

**Opravy**
- Brzda se zastaví i tehdy, když archiv přijme spojení, ale neodpovídá (noční výpadky). Dřív každé volání čekalo
  přes dvě minuty.
- `anno.py`: filtr podle listu (`ANNO_TITLE`) vracel vždy 0 výsledků.

**Návody**
- ZA Opava: detail svazku neotvírat přímou adresou (ukáže jiný svazek), raději trvalým odkazem `permalink?xid`.
  Vestavěný prohlížeč aplikace Claude archiv odmítne, okno aspoň 1400×900, CAPTCHA řeší uživatel.
- SOA Litoměřice: hledání přes pole Místo, vyzkoušený úryvek pro adresy snímků, jak poznat blokaci.
- MZA: sčítací operáty 1857–1921 (jen v prohlížeči). Nástroj na stahování snímků z MZA nebude, archiv to zakázal.
- Claude in Chrome: výstup JavaScriptu s adresou rozšíření zablokuje – jak to obejít.
- Svazky „dosud uložené na matričním úřadě“, knihy řazené po vsích (neúplný popis, samostatné knihy vsí, pasti
  rejstříků) a posun mezi číslem v rejstříku a snímkem.
- Mapy stabilního katastru: jak se dostat k indikační skice a jak ji číst.
- Výpadky archivů: co dělat, když archiv večer nebo v noci neodpovídá.

Děkuji všem, kdo poslali zkušenosti e-mailem.

## 0.8.0 – 4. 11. 2026

Bezpečná aktualizace projektu (vlastní úpravy zůstanou), rychlé stahování z ARONu a přesnější kontrola dat.

**Nové**
- Aktualizace projektu už nepřepisuje vlastní úpravy webu a nástrojů. Projekt si pamatuje šablonu, ze které vznikl,
  a při aktualizaci každý soubor buď přepíše (neupravený), nechá (šablona se nezměnila), nebo sloučí obě změny.
  Kde to nejde, nechá soubor beze změny a Claude s vámi projde, co je nového a co je vaše úprava. Projekt ze starší
  verze se při první aktualizaci přepíše jako dřív, ale původní soubory (nově i `tools/`) zůstanou v záloze
  v `pracovni/` (#79, PR #88).
- ARON: snímek se stahuje celý jedním požadavkem (jako tlačítko „stáhnout“) místo desítek dlaždic. Stránka, která
  trvala minuty, je tu za sekundu, v plném rozlišení přesně původní sken. Zmenšení a výřez se dělají z disku a další
  výřezy téže stránky už archiv nezatěžují.
- `kontrola.py` hlásí sňatek, který nejmenuje partnera z rodokmenu (druhý sňatek vdovce u první ženy), a číslo domu,
  které žádný citovaný zápis nedokládá (#80, PR #86). U předků bez obce na mapě ukáže slova, která vypadají jako obec
  (#81).

**Opravy**
- `mista.py` hledá jen sídla – už nenajde bar nebo kadeřnictví stejného jména – a varuje, když je nové místo přes
  50 km od ostatních (stejnojmenná obec jinde) (#81, PR #85).
- Mezipaměť obrázků ukládá jen celé obrázky: přerušené stažení se neuloží a zkrácený snímek se stáhne znovu.
- Aktualizace projektu neslučuje `package-lock.json`, vezme nový.

**Návody**
- SOA Třeboň: nástroj `trebon.py` je na žádost archivu odstraněn (licence DigiArchivu nepovoluje stahování
  snímků skripty, #91). Matriky se čtou v prohlížeči jako dosud.

Aktualizaci projektu napsal pavelzbornik (PR #88), stejně jako opravu `mista.py` (PR #85) a nové kontroly
(PR #86). Děkuji i všem, kdo poslali zkušenosti e-mailem.

## 0.7.2 – 6. 11. 2026

Popis dat doplněný o výpočet věku.

**Návody**
- Popis dat (`data.md`, `osoby.py`): datum psát hned za značku `*`/`×`/`†` a u narození co nejpřesněji –
  podle něj web počítá věk.

## 0.7.1 – 6. 11. 2026

Věk osoby u událostí na webu.

**Nové**
- Web na stránce osoby ukazuje za datem sňatku a úmrtí věk osoby v té době, např. „× 20. 6. 1919 (29 let)“.
  Věk je i u matričních zápisů osoby (kromě křtu) a u sňatku na stránce rodiny („ženich 29 let, nevěsta 24 let“).
  Když známe jen rok nebo je údaj pravděpodobný, píše se „asi“. U malých dětí se ukazují měsíce nebo dny.
  Počítá se z dat, která už v projektu jsou, takže stačí aktualizovat projekt a znovu sestavit web.

## 0.7.0 – 3. 11. 2026

Sdílená mezipaměť obrázků: každý snímek se z archivu stáhne jen jednou. A kontrola, která nenechá prázdné rody a mapu.

**Nové**
- Mezipaměť obrázků pro všechny projekty na počítači (`~/.cache/rodokmen_snimky`, nejvýš 5 GB, staré se mažou
  samy). Snímek nebo dlaždici, kterou už nějaký nástroj stáhl, vezme příště z disku bez dotazu na archiv. Porta
  fontium dělá výřezy a náhledy z uloženého snímku. Kolik se ušetřilo, ukáže `cache.py stav` (#71, PR #60).
- eBadatelna (SOA Praha): snímek načtený v prohlížeči se uloží do mezipaměti a dál se čte z disku. Při návratu
  ke snímku (rejstřík, opakované čtení) už archiv nedostane žádný dotaz. `cache.py uloz … --nahled x.jpg` uloží
  snímek a rovnou udělá náhled 1600 px.
- `kontrola.py` hlásí známé pradědečky a prababičky (8–15) bez rodu v `LINES` a doložené předky, jejichž obec
  chybí na mapě. Upozornění, že je čas napsat příběh rodu, přijde i bez vyplněných rodů.

**Opravy**
- Hlídač sítě už nezamítá heredoc, který jen obsahuje text „import http.client“ v řetězci.
- `aron_img.py` si vytvoří výstupní složku sám.

**Návody**
- MZA: listovat v otevřené stránce (návrat je z mezipaměti prohlížeče), stránku neobnovovat. SOA Třeboň stahuje
  při každém zobrazení snímku všechno znovu – přečíst všechny potřebné zápisy najednou.
- Fáze 2: rod do `LINES` hned, jak je znám pradědeček nebo prababička, a každou novou obec do mapy.
- `matriky.md`: náboženství dětí ze smíšených manželství, jiné křestní jméno než v dospělosti, jméno opravené
  v zápisu, ale původní v rejstříku.

Mezipaměť navrhl MarekLu (#71) a první verzi napsal AdamFiser (PR #60). Děkuji i všem, kdo poslali zkušenosti
e-mailem.

## 0.6.4 – 3. 11. 2026

SOA Praha jen přes prohlížeč, orientace v knihách řazených po vsích, opravy nástrojů.

**Nové**
- SOA Praha (eBadatelna) od 2. 11. nástroj rodokmen zakazuje (robots.txt, HTTP 403). Skill proto čte středočeské
  matriky a archiválie jen v prohlížeči eBadatelny: výřez zápisu vykreslí ze snímku, který prohlížeč už načetl,
  a uloží snímek obrazovky. `ebadatelna.py` je zatím vypnutý (kromě odkazů) a brzda skripty na soapraha.cz
  zastaví (#72).
- Nástroj `mapa_knihy.py` pro knihy řazené po vsích: horní pruhy každého N-tého snímku pod sebou (stavba knihy
  na jednom obrázku) nebo sloupec se jmény z několika snímků vedle sebe. ARON, Porta fontium, AHMP, nebo
  z uložených snímků obrazovky (#12).
- Brzda: `slusne.py zastav <web>` – když archiv odmítne prohlížeč, stopka platí i pro skripty a pomocníky.

**Opravy**
- Policejní přihlášky: když portál přiškrtí přístup, umí vrátit kartu úplně jiné osoby. Nástroj teď ověří,
  že karta patří k hledání, jinak skončí chybou a nic neuloží. Brzda pro digi.nacr.cz 1 dotaz za 4 s.
- Vějíř: předek, který je v rodokmenu dvakrát, má na obou místech celou větev předků (#31). Velký plakát
  na pomalejším počítači už nehlásí falešnou chybu.
- Import GEDCOM z MyHeritage: český znak rozdělený na konci řádku se už nerozbije.
- `aron_img.py`: méně souběžných stahování (na macOS padal překlad adres), srozumitelné hlášky u svazku bez
  snímků, neexistujícího svazku a výpadku certifikátu ARONu; bez argumentů vypíše nápovědu (stejně
  `kramerius.py`).
- `kontrola.py`: žádné falešné poplachy u „nejsou dluhy“ a u data dovětku.
- `overit.py` si vytvoří výstupní složku sám.

**Návody**
- Čtení v prohlížeči: tempo 5–10 s mezi stránkami, jeden prohlížeč na archiv, při 403/429/503 hned skončit;
  když nejde ani prohlížeč, pošle snímky obrazovky uživatel.
- `matriky.md`: knihy řazené po vsích – nejdřív popis knihy a rejstřík, mapa knihy, montáž sloupců, pasti.
- MZA: doména actapublica.eu archivu nepatří.

Blokaci eBadatelny nahlásil george190321 (#72), chybu vějíře michalspondr (#31). Děkuji i všem, kdo poslali
zkušenosti e-mailem.

## 0.6.3 – 3. 11. 2026

Opravy po hlášeních z praxe.

**Opravy**
- Brzda: `slusne.py curl` se bez `-A` představí stejně jako nástroje. Porta fontium výchozí „curl“ odmítá (403)
  a brzda to brala jako zablokování archivu.
- SOA Litoměřice změnil koncem října cesty k obrázkům – `soal_zoomify.py` je potřeba dávat celou adresu
  obrázku (návod upraven).

**Návody**
- Příprava (Fáze 0): na macOS ověřit https – Python z python.org po instalaci nemá certifikáty.
- Prohlížeč pro Clauda: jak nainstalovat doplněk Playwright (README a příprava).
- Archivní mapy ČÚZK na nové adrese ags.cuzk.gov.cz/archiv.

Děkuji všem, kdo poslali hlášení e-mailem.

## 0.6.2 – 2. 11. 2026

SOA Třeboň jen přes prohlížeč.

**Nové**
- SOA Třeboň od 2. 11. odmítá stahovací nástroje (`trebon.py` dostává HTTP 403). Skill proto čte jihočeské
  matriky jen v prohlížeči archivu: přiblíží zápis a uloží snímek obrazovky, výřez pak jako u jiných archivů.
  `trebon.py` je zatím vypnutý a brzda skripty na digi.ceskearchivy.cz zastaví.

**Návody**
- `portaly.md`: SOA Třeboň a MZA Brno – vyzkoušené úryvky pro přiblížení zápisu v prohlížeči archivu,
  u Třeboně i trvalý odkaz přímo na zápis.

Kdo pracoval s `trebon.py`: Claude teď místo něj otevře prohlížeč (Playwright). Bez prohlížeče pošlete
snímky obrazovky sami. Děkuji všem, kdo na blokaci upozornili e-mailem.

## 0.6.1 – 2. 11. 2026

MZA Brno jen přes prohlížeč, opravy brzdy a hlídače na Windows.

**Nové**
- MZA Brno (Acta Publica) od 2. 11. blokuje stahovací skripty. Skill proto čte snímky jen v jejich prohlížeči:
  přiblíží zápis a uloží snímek obrazovky (Playwright), výřez pak jako u jiných archivů. Bez prohlížeče pošle
  snímky obrazovky uživatel sám. Skriptem jde jen hledání knih, ostatní adresy MZA brzda zastaví (#64).
- Brzda: když archiv odmítne podruhé za 24 hodin, stopka trvá 2 hodiny, potřetí 8 hodin (#53).
- Brzda hlídá i `curl`, `python` a `bash` spuštěné z Pythonu (#53).

**Opravy**
- Windows: hlídač sítě bez Git for Windows zamítal každý příkaz. Nově se spouští bez shellu, takže funguje
  v Git Bashi i v PowerShellu, i v projektu sdíleném přes OneDrive.
- Windows: brzda nepoznala u `curl` odmítnutí archivu (429/503) a po zablokování poslala další dotaz;
  `slusne.py bash` spuštěný z PowerShellu nebrzdil `curl` uvnitř skriptu (#53).
- Windows se Smart App Control: když `curl` z Gitu nejde spustit, brzda použije systémový `curl.exe`.
- Hlášky brzdy a hlídače na Windows bez rozsypané češtiny.
- Hlídač pozná i `import json, urllib.request`, `python -c "…"`, `bash -c "curl …"` a nástroj Monitor.

**Návody**
- `portaly.md`: MZA – postup v prohlížeči a tipy, jak listovat méně (části matriky, rejstříky, strana → snímek).
- `portaly.md`: židovské matriky Národního archivu ve VadeMeCum místo badatelna.eu (#54).
- README: jak aktualizovat skill (#58).

Kdo má na Windows zapnutý hlídač a Claude mu zamítá každý příkaz: nechte Claude aktualizovat projekt
(nabídne to sám), nebo hlídač vypněte příkazem `novy_projekt.py <projekt> --bez-hlidace`.

Opravy pro Windows a testy připravil svamberk (#53), blokaci MZA nahlásil HonzinaThor (#64).
Děkuji i všem, kdo e-mailem poslali zkušenosti z Windows a nápady k MZA.

## 0.6.0 – 2. 11. 2026

Brzda proti zablokování archivem.

**Nové**
- Brzda `tools/slusne.py`: společný limit dotazů pro každý archiv a všechny procesy na počítači
  (stránky 1 za 2 s, obrázky 10 za s). Když archiv dá najevo, že ho zatěžujeme, stahování se na 30 minut
  zastaví. Nástroje ji mají samy, vlastní skripty a `curl` se spouštějí přes ni (#45).
- Volitelný hlídač sítě (`novy_projekt.py --hlidac`): zamítne příkazy, které by šly na archiv mimo brzdu.
- Projekt má v `.claude/settings.json` zakázané přímé `curl` a `wget`.

**Opravy**
- Úvodní stránka webu s prázdným úvodem už nevypíše „0“.
- `kontrola.py`: žádné falešné poplachy u obce Petrovice nebo kontaktu „Petrovi“, zápisy z hypotéz
  se počítají jako citované, chybějící přihlašovací otázku hlídá až nasazení.
- Legenda vějíře neusekne popis rodu na „čp.“, „roz.“ a podobně.
- `novy_projekt.py --help` už nezaloží složku „--help“.

**Návody**
- SKILL.md: „Šetrně k archivům“ – síť jen přes brzdu, i u pomocníků, na jeden archiv nejvýš jeden pomocník.

Brzdu navrhl MarekLu (#45). Děkuji i všem, kdo poslali vlastní vyzkoušená řešení a zkušenosti s blokacemi.

## 0.5.0 – 24. 10. 2026

Zpětná vazba uživatelů (přes čtyřicet podnětů od šesti lidí).

**Nové**
- `zapis.py` – změní jednu položku dat a formát souboru nechá beze změny.
- `kontrola.py`: schválené citlivé zmínky (`citlive_schvaleno` ve `web.json`) a hranice 100 let.
- `mista.py` zkusí i sousední země.

**Opravy**
- Bezpečnost: otevřené přesměrování po přihlášení na webu.
- Konce řádků LF ve všech zápisech nástrojů.
- `soal_zoomify` bez `montage` (padal na ImageMagick 7.1.2), 4 vlákna, úklid dočasné složky.
- ImageMagick 6 (`convert`) mimo Windows.
- `vyrez` a `overit` odmítnou souřadnice v pixelech.
- `aron_search` při chybě opakuje dotaz.
- Mapa na webu přes celou šířku.

**Návody**
- ZA Opava (přepsáno), MZA Acta Publica, Geneteka API, rejstříky v Matricule.
- Druhopisy, roční výtahy, obce mezi farami, nejisté datum, chybějící nejmladší svazky.
- Přihlášení k Netlify v agentovi, oběti 2. světové války.

## 0.4.7 – 22. 10. 2026

**Opravy**
- Roky „– před 1888“ / „po 1921“ ve vějíři i na webu.
- `policie_prihlasky.py`: karta i pro pořadí nad 20.
- Konce řádků LF (`.gitattributes`, `novy_projekt` převede `.sh`).

**Návody**
- Příbuzenství doslova, datum sňatku ve křtu, špatný měsíc v oddacím zápisu, posun snímek–strana, Windows.

## 0.4.6 – 22. 10. 2026

**Opravy**
- UTF-8 výstup ve všech nástrojích (#11).
- Certifikát Porta fontium.
- `ged_import` čte Brother's Keeper (ANSI, česká data).
- `trebon`: hláška pro neznámá místa.

**Návody**
- winget, kontrola Pythonu, rejstřík místo chybějící matriky, pomocníci, Geneteka.

## 0.4.5 – 22. 10. 2026

**Opravy**
- `trebon.py`: místo bez diakritiky a mezer.
- `soal_zoomify` stahuje jen ze serverů archivů.
- `ramecek` ověří ImageMagick před zápisem.
- `.claude/launch.json` pro náhled webu v Claude desktop.

**Návody**
- Netlify Team protection, civilní matriky v Třeboni, posun stran v eBadatelně, víceznačné obce, heredoc ve Windows.

## 0.4.4 – 22. 10. 2026

**Opravy**
- Kontrola ImageMagicku před stahováním.
- `aron_search`: víc slov a řazení podle fary.
- Kontrola nefunkčních odkazů v textech webu.
- ZA Opava přes `soal_zoomify`.

**Návody**
- Rejstříky podle německého pravopisu.

## 0.4.3 – 21. 10. 2026

**Opravy**
- `overit.py` bere souřadnice jako zlomky.

**Návody**
- Rejstříky o pár stran vedle, evangelické a židovské matriky, údaje z cizích stromů ověřit jménem.

## 0.4.2 – 21. 10. 2026

**Nové**
- Claude sám nabídne aktualizaci projektu (verze skillu v `VERZE`, projekt si ji pamatuje v `.skill_verze`).
- Aktualizace projektu přepíše i změněné šablony webu (se zálohou do `pracovni/`); export odmítne starou šablonu přihlášení (#9).

**Opravy**
- `ftb_export`: vazby v rodinách jen na osoby, které jsou v exportu (#4).
- Porta fontium: odkaz spárovaný přímo se snímkem, kontrola výřezu, čekání po HTTP 429 a pauza mezi požadavky (#5).

## 0.4.1 – 21. 10. 2026

**Nové**
- Vedlejší nálezy se nezahazují (jedna věta v deníku).
- Hřbitovy jako doplňující otázka k úmrtí; formulace k hrobům bez návrhů na otevírání.
- FamilySearch: snímky filmů a limit 429.

**Bezpečnost** (podle externí analýzy)
- Nasazení bez přihlašovací otázky skončí chybou, v cookie jen otisk odpovědi.
- Escapování v mapě, v tooltipu mapy a v legendě vějíře.
- Cache ARON ve složce projektu, `novy_projekt` nepíše přes symlinky.

## 0.4.0 – 21. 10. 2026

**Nové**
- `portafontium.py` – matriky SOA Plzeň bez prohlížeče.
- `ebadatelna.py` – matriky a archiválie SOA Praha bez prohlížeče.
- `ftb_export.py` – záloha MyHeritage (`.ftb`) → GEDCOM a přehled přímé linie.
- Podpora Windows (Python bez `python3`, UTF-8, limit délky příkazu, Chrome/Edge).
- Bohatší ukázková rodina, licence MIT, upozornění v README, odkazy na genealogické společnosti, hlášení chyb přes issues.

**Opravy**
- `ged_import --osoby` escapuje jména (uvozovky ve jménu rozbily `osoby.py`).
- `vyrez.py` maže EXIF/GPS z fotek a otáčí je podle orientace.
- `fan_chart.py`: předek starší než 10. generace neshodí vějíř ani export webu.
- `ebadatelna.py`: stránkování u obcí s víc než 50 knihami; `portafontium.py`: název fary s diakritikou.

## 0.3.0 – 20. 10. 2026

- Oprava roků u neznámého narození.
- Policejní přihlášky, SOA Litoměřice.
- Pomocníci na modelu Sonnet, sporná čtení.

## 0.2.0 – 16. 10. 2026

Poučení z prvního ostrého projektu.

- Nové nástroje: `trebon.py`, `ahmp_*`, `matricula_*`, `anno*`, `kramerius.py`, `overit.py`, `ged_import.py`, `napady.py`.
- Metodika: začínat od nejmladšího zápisu, ověřování pomocníků, noviny u úředníků a vojáků.
- Zajímavosti průběžně a „Příběh rodu“ s konceptem ke schválení.
- `kontrola.py`: citlivé údaje z 20. století na webu.

## 0.1.0 – 16. 10. 2026

První verze: průvodce, nástroje, šablona webu a ukázka.
