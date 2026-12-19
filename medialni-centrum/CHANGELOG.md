# Mediální centrum – přehled změn

## 1.10.0 (2026-12-19)

- Klepnutím na štítek baterie se otevřou podrobnosti: kdy bude nabito, do kdy vydrží, rychlost nabíjení/vybíjení, výkon, stav (opotřebení) baterie.
- Graf historie nabití za 24 hodin nebo 7 dní, se zvýrazněným nabíjením.
- Historie baterie se zapisuje do C:\MedialniCentrum\baterie-log.txt (posledních 8 dní, je i v diagnostice).

Stáhnout: [Tatka-tablet-1.10.0.zip](verze/Tatka-tablet-1.10.0.zip)

## 1.9.3 (2026-12-19)

- Nový soubor 5-DIAGNOSTIKA.cmd: posbírá informace o tabletu, ovladačích, pádech, baterii a paměti do ZIPu na ploše (nic nemění).

Stáhnout: [Tatka-tablet-1.9.3.zip](verze/Tatka-tablet-1.9.3.zip)

## 1.9.2 (2026-12-19)

- Menší zátěž: kontrola dlaždic a lišty běží řidčeji a jen když je to potřeba (hlavně při přehrávání v pozadí).
- Diagnostika zamrzání: každou minutu se zapisuje volná paměť a spotřeba prohlížeče do C:\MedialniCentrum\diag-log.txt.

Stáhnout: [Tatka-tablet-1.9.2.zip](verze/Tatka-tablet-1.9.2.zip)

## 1.9.1 (2026-12-19)

- YouTube, YouTube Music, Karaoke, Hudba z mobilů a Internet se otevřou přes celou obrazovku (i při návratu do už otevřeného okna).
- Vypnout jde v C:\MedialniCentrum\nastaveni.txt (CelaObrazovka = ne).

Stáhnout: [Tatka-tablet-1.9.1.zip](verze/Tatka-tablet-1.9.1.zip)

## 1.9.0 (2026-12-19)

- Ovládání tabletu z mobilu: Nastavení → Ovládání z mobilu ukáže QR kód, mobil se připojí přes Wi-Fi.
- Na mobilu je živý obraz tabletu – klepnutí do obrazu klepne na tabletu.
- Ovládací prvky na mobilu: Menu, Zavřít, pauza, šipky, hlasitost, dlaždice, výstup zvuku, režim obrazu a ovladač televize.
- Přístup chráněný kódem v QR; tlačítkem Nový kód se odpojí všechny mobily. Ovládání z mobilu jde vypnout.
- Instalace přidá pravidlo firewallu (jen domácí síť); u aktualizace se o něj mediální centrum řekne samo.

Stáhnout: [Tatka-tablet-1.9.0.zip](verze/Tatka-tablet-1.9.0.zip)

## 1.8.0 (2026-12-19)

- Zapnutí televize z tabletu: probuzení po síti (Wake-on-LAN) a povel „probudit“. Televize musí mít zapnuté probuzení po síti.
- Videa jde poslat na televizi: v dlaždici Videa „Přehrávat na: Televize“ (přes Chromecast ve VLC).
- Tlačítko „Na televizi“ u OBRAZ: bezdrátové zrcadlení celé obrazovky (u televizí s Miracastem).
- Nápověda a návod doplněny o zapnutí televize a promítání.

Stáhnout: [Tatka-tablet-1.8.0.zip](verze/Tatka-tablet-1.8.0.zip)

## 1.7.0 (2026-12-19)

- Nová dlaždice Televize: dálkový ovladač na Android TV / Google TV (jako aplikace remoteATV).
- Ovládání: šipky a OK, Zpět, Domů, hlasitost, ztlumit, kanály, vstup, zapnout/vypnout, přehrát/pauza, nabídka; spuštění YouTube a Netflixu na televizi.
- Párování: tablet sám najde televize v síti, kód z televize se opíše tlačítky na obrazovce. Jen jednou.
- Nápověda doplněna o ovladač televize.

Stáhnout: [Tatka-tablet-1.7.0.zip](verze/Tatka-tablet-1.7.0.zip)

## 1.6.0 (2026-12-19)

- Nápověda přímo v mediálním centru: tlačítko ? nahoře nebo Nastavení → Nápověda. Obsah s rychlými skoky na jednotlivé části.
- Aktualizovaný návod k instalaci (stažení z GitHubu, odblokování ZIPu, všechny otázky instalace, ruční doinstalování programů, odinstalování).

Stáhnout: [Tatka-tablet-1.6.0.zip](verze/Tatka-tablet-1.6.0.zip)

## 1.5.0 (2026-12-19)

- Stav baterie vedle hodin: procenta, ⚡ = nabíjí se, ✓ = nabito na nabíječce.
- Zelená = na nabíječce, červená = pod 20 % na baterii; pod 15 % upozornění „Připoj nabíječku“.
- Stav baterie je i v Nastavení → O tabletu.

Stáhnout: [Tatka-tablet-1.5.0.zip](verze/Tatka-tablet-1.5.0.zip)

## 1.4.0 (2026-12-19)

- Nastavení → Režim tabletu: přepnutí mezi režimem tabletu a plochou (po potvrzení se tablet restartuje).
- Instalace se na Windows 10 zeptá, jestli má tablet startovat v režimu tabletu, na plochu, nebo nechat, jak je.

Stáhnout: [Tatka-tablet-1.4.0.zip](verze/Tatka-tablet-1.4.0.zip)

## 1.3.3 (2026-12-19)

- Funguje v režimu tabletu: ⌂ Menu a ✕ Zavřít vrátí rovnou do mediálního centra, ne na Start.
- Instalace už režim tabletu nevypíná.
- Návod: jak si mediální centrum připnout jako dlaždici na Start.

Stáhnout: [Tatka-tablet-1.3.3.zip](verze/Tatka-tablet-1.3.3.zip)

## 1.3.2 (2026-12-19)

- Mediální centrum je i v nabídce Start (doplní se i při aktualizaci).

Stáhnout: [Tatka-tablet-1.3.2.zip](verze/Tatka-tablet-1.3.2.zip)

## 1.3.1 (2026-12-19)

- Instalace: klepnutí prstem do okna nastavení už skript nepozastaví (vypnutý režim „Vybrat“).
- Instalace: když se program nepodaří stáhnout přímo, zkusí se nainstalovat přes winget (VLC, FastStone, IrfanView).
- Návod: jak odpovídat na otázky přes dotykovou klávesnici.

Stáhnout: [Tatka-tablet-1.3.1.zip](verze/Tatka-tablet-1.3.1.zip)

## 1.3.0 (2026-11-29)

- Aktualizace se hledají automaticky – minutu po spuštění a pak každých 6 hodin.
- Když je nová verze, tablet ukáže okno se změnami a zeptá se, jestli aktualizovat (jen v hlavním menu, ne při přehrávání).
- Na tlačítku Nastavení se objeví „• nová verze“, dokud se neaktualizuje.
- Automatické hledání jde vypnout v C:\MedialniCentrum\nastaveni.txt (AutoAktualizace = ne).

Stáhnout: [Tatka-tablet-1.3.0.zip](verze/Tatka-tablet-1.3.0.zip)

## 1.2.0 (2026-11-29)

- Druhé klepnutí na YouTube, YouTube Music, Karaoke nebo Internet vrátí už otevřené okno – neotevírá se nové.
- Dlaždice běžící aplikace má bílý rámeček a ukazuje, co je otevřené (název videa nebo písničky).
- Ovládací lišta: nové tlačítko ⌂ Menu – návrat do menu, hudba hraje dál (třeba kvůli přepnutí zvuku).
- Tlačítko ✕ Zavřít na liště aplikaci zavře (dřív ✕ Zpět).

Stáhnout: [Tatka-tablet-1.2.0.zip](verze/Tatka-tablet-1.2.0.zip)

## 1.1.0 (2026-11-29)

- Ovládací lišta u pravého okraje nad YouTube, videem a fotkami: Zpět, hlasitost + / −, přepnutí výstupu zvuku.
- Lišta se po chvíli sama schová do záložky ◀, klepnutím ji vysuneš.
- Nastavení → Vyhledat aktualizace: zjistí novou verzi, ukáže změny a nainstaluje ji.
- Soubor 4-AKTUALIZOVAT.cmd pro aktualizaci bez internetu.
- V Nastavení → O tabletu je vidět verze mediálního centra.

Stáhnout: [Tatka-tablet-1.1.0.zip](verze/Tatka-tablet-1.1.0.zip)

## 1.0.1 (2026-11-29)

- Plovoucí tlačítko ✕ Zpět nad prohlížečem fotek a videem – zavření bez klávesnice.

Stáhnout: [Tatka-tablet-1.0.1.zip](verze/Tatka-tablet-1.0.1.zip)

## 1.0.0 (2026-11-29)

- První verze: dlaždice YouTube, YouTube Music, Karaoke, Hudba z mobilů, Videa, Fotky, Soubory, Internet.
- Přepínání obrazu (tablet / projektor / duplikovat / rozšířit) a výstupu zvuku, hlasitost.
- Instalace VLC a prohlížeče fotek (FastStone nebo IrfanView), zjištění informací o tabletu.
- Automatické spouštění po zapnutí a jeho vypnutí.

Stáhnout: [Tatka-tablet-1.0.0.zip](verze/Tatka-tablet-1.0.0.zip)

