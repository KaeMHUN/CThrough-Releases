# CThrough

**Vizuális ESP32-fejlesztőkörnyezet Windowsra, magyar és angol felülettel.**

A CThrough-ban blokkokból építheted fel a programodat, miközben mellette látod a hozzá tartozó Arduino C++ kódot. Ha kijelölsz egy blokkot, a megfelelő sorok is kiemelést kapnak. A debuggerben lépésenként követheted, hogyan változnak a változók és a virtuális GPIO-lábak állapotai.

**[Letöltés Windows 10 és 11 rendszerre (x64)](https://github.com/KaeMHUN/CThrough-Releases/releases)** · [A v0.4.2 előzetes kiadás részletei](https://github.com/KaeMHUN/CThrough-Releases/releases/tag/v0.4.2)

## Első indítás

1. A kiválasztott kiadás **Assets** részében töltsd le a `CThrough-…-windows-x64.7z` fájlt. A GitHub által készített *Source code* archívumokban nincs benne a program.
2. Csomagold ki a teljes archívumot egy írható mappába. Hagyd az erőforrásmappákat az alkalmazás mellett.
3. Indítsd el a **CThrough.exe** fájlt. Külön telepítőre nincs szükség.

## Próbáld ki panel nélkül

Első indításkor egy üres projekt fogad. A **Fájl → LED-villogtató példa** menüponttal nyisd meg a Blink mintát.

1. Kattints a `setup()` részben a lábat beállító blokkra. Keresd meg a kiemelt `pinMode` sort a C++ előnézetben.
2. A `loop()` részben nézd meg, hogyan váltják egymást a kimenetet kapcsoló és a várakozó blokkok.
3. Nyisd meg az **Ellenőrzősáv → Debugger** fület. Indítsd el a szimulációt, majd figyeld a **Virtuális lábak** oszlopban a HIGH és LOW állapotokat.
4. Módosítsd a várakozási időt, és figyeld meg a változást a generált kódban. Mentsd el a saját változatodat `.ctp` projektként.

A debugger blokkszintű szimulációt végez. A valódi panel időzítését és a külső eszközök működését hardveren is ellenőrizd.

## Mit építhetsz vele?

| Feladat | Eszközök |
| --- | --- |
| Programlogika | Elágazások, ciklusok, változók, függvények, makrók és állapotgépek |
| C++ szerkesztés | Osztott nézet, több forrásfájl, export és részleges visszaalakítás blokkokká |
| Bekötés tervezése | Hardvertervező, GPIO-panelrajz és mentéskor a felismert lábakról készülő `_lábkiosztás.txt` |
| Kijelzők | Kijelzőtervező és a beépített LiquidCrystal-blokkok virtuális karakteres LCD-je |
| Hibakeresés | Töréspontok, előre- és visszalépés, virtuális bemenetek, változók és UART |
| Mérés a panelen | Soros monitor, adatfigyelő és oszcilloszkóp |
| Bővítés | Arduino-könyvtárkezelő, saját blokkok és szerkeszthető, automatikusan generált blokkok |

## Fordítás és feltöltés ESP32-re

A fordításhoz és a feltöltéshez szükséged lesz az **Arduino CLI** programra és a megfelelő ESP32-panelcsomagra. A CThrough ESP32, ESP32-C3 és ESP32-S3 profilokat is tartalmaz.

Ha például **DOIT ESP32 DEVKIT V1** panelt használsz, válaszd ki ezt a **Panel** listában, majd a hozzá tartozó soros portot a **Port** mezőben. Az **USB Feltöltés** után a **Konzol** fülön követheted a fordítást és a feltöltést. Megfelelően előkészített eszközön Wi-Fi OTA is használható.

## Hasznos gyorsbillentyűk

| Művelet | Billentyű vagy egér |
| --- | --- |
| Több blokk kijelölése | Ctrl + bal kattintás |
| Másolás és beillesztés | Ctrl+C és Ctrl+V |
| Kijelölt blokkok törlése | Del |
| Megjegyzés hozzáadása a generált kódhoz is | Jobb kattintás a blokk címén |
| A kijelölt blokk online súgója, ha elérhető | F1 |

## Projektek és frissítések

A `.ctp` projektek JSON-formátumúak. A korábbi `.bf.json` fájlokat is megnyithatod. A program megjegyzi az utolsó projektet, váratlan leállás után pedig külön projektként állíthatod helyre a mentett piszkozatot. Megosztás előtt ellenőrizd, hogy a projekt nem tartalmaz-e Wi-Fi- vagy OTA-jelszót.

A **Beállítások → Alkalmazásfrissítés** oldalon kapcsold be az **Előzetes kiadások fogadása** lehetőséget, ha a tesztverziókat is szeretnéd látni, majd válaszd az **Ellenőrzés most** gombot. A frissítő ellenőrzi a kiadási jegyzék aláírását és a csomag épségét. Az automatikus letöltést és a kilépéskori frissítést külön engedélyezheted.

A v0.4.0-ról először kézzel kell áttérni egy frissítőt tartalmazó kiadásra.
