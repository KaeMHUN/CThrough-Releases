# CThrough

A **CThrough** egy natív Windows-alkalmazás, amellyel Arduino- és ESP32-projekteket építhetsz fel blokkokból, ellenőrizheted és szerkesztheted a generált C++ kódot, szimulálhatod a működést a beépített debuggerrel, majd közvetlenül lefordíthatod és feltöltheted a programot a panelre.

* **Platform:** Windows x64 (hordozható `.7z` csomag, telepítő nélkül)
* **Nyelvek:** Magyar és angol (állítható betűméretekkel)
* **Projektformátum:** `.ctp` (támogatja a korábbi `.bf.json` fájlok megnyitását is)

---

## Indítás és telepítés

1. Töltsd le a legfrissebb `CThrough-*-windows-x64.7z` csomagot.
2. Csomagold ki teljes egészében egy tetszőleges mappába (az erőforrásmappák maradjanak a program mellett).
3. Indítsd el a `CThrough\CThrough.exe` fájlt.

* **Első indítás:** Egy üres `NewProject` nyílik meg (a *Blink* példa a Fájl menüből tölthető be). A későbbi indításoknál a program az utoljára megnyitott projektet és az ablakméretet is megjegyzi.
* **Automatikus mentés és helyreállítás:** Módosításkor körülbelül 10 másodpercenként biztonsági másolat készül a projektről és a C++ piszkozatról. Váratlan leállás után a helyreállítás külön projektként nyílik meg, így az eredeti fájl nem sérül.

---

## Alkalmazásfrissítés

A **Beállítások → Alkalmazásfrissítés** oldalon érhető el a beépített frissítő, amely induláskor ellenőrzi az új kiadásokat.

* Az automatikus letöltés, a kilépéskori csere és az előzetes (pre-release) verziók fogadása alapértelmezetten ki van kapcsolva.
* Frissítéskor a régi programfájlok biztonsági mentésként a `CThrough-backup-*` mappába kerülnek, a saját projektjeid és pluginjaid érintetlenek maradnak.
* A `v0.4.0`-ról történő első váltás kézi kicsomagolást igényel.

---

## Főbb funkciók

### Blokkszerkesztő és C++ előnézet
Alapértelmezett nézetben balról jobbra a blokkpaletta, a folyamatábra, a blokkbeállítások és a C++ előnézet látható. A nézetek és a panelek láthatósága a **Beállítások** menüben kapcsolható.

* **Szerkesztés:** `Ctrl + bal kattintás` a többes kijelöléshez, a kijelölt blokkok együtt mozgathatók. `Ctrl+C` / `Ctrl+V` másolás és beillesztés, `Del` törlés.
* **Ágak és függvények:** A hamis ág balra, az igaz jobbra nyílik, a ciklusmag jobbra behúzott. Saját makrók és függvények a `setup()` és `loop()` mellett szerkeszthetők.
* **Megjegyzések és súgó:** Jobb kattintással megjegyzés fűzhető a blokkokhoz (a C++ kódban külön `//` sorba kerül). Az `F1` megnyitja a kijelölt blokk súgóját.
* **Kétnyelvű megjelenítés:** Magyar felületen a blokkok címsorában a parancs neve és a magyar megfelelője is megjelenik.
* **Kód-szinkronizáció:** A kijelölt vagy éppen futó blokk a C++ előnézetben is kiemelést kap. Több forrásfájl és a visszavonás is támogatott.

### Ellenőrzősáv és beépített debugger
A fejléc **Ellenőrzősáv** gombjával egyetlen kattintással megnyitható az öt fül: **Debugger → Soros monitor → Adatfigyelő → Fordítási hibák → Konzol**.

* **Blokkszintű szimuláció:** A debugger 5 oszlopban mutatja a vezérlést és töréspontokat, a virtuális bemeneteket, a virtuális lábakat, a változókat és az UART-kimenetet.
* **Léptetés és visszalépés:** Az automatikus léptetés 75 ms és 10 s között állítható, és akár **32 lépést vissza is tudsz lépni**.
* **Virtuális karakteres LCD:** A szimulátor támogatja a beépített LiquidCrystal-blokkokat, a kijelző tartalma a *Debugger → Változók* oszlopban látható.
* *Megjegyzés: A debugger szoftveres blokkszimulációt végez, valódi JTAG-kapcsolatot vagy teljes hardveremulációt nem biztosít.*

### Panelek, GPIO-nézet és lábkiosztás
* **Támogatott panelek:** DOIT ESP32 DEVKIT V1, valamint általános ESP32, ESP32-C3 és ESP32-S3 profilok.
* **Fizikai panelrajz:** A blokkbeállítások alatt látható a panel felülnézete, amely a szimulált jelszinteket is megjeleníti.
* **Automatikus lábkiosztás:** Mentéskor a projekt mellé elkészül a `<projektnév>_lábkiosztás.txt`, amely a fizikai csatlakozósorrendben (bal és jobb oldal, az antennától az USB felé) összesíti az összes felhasznált lábat és megjegyzést.

### Könyvtárak és beépített tervezők
* **Arduino könyvtárkezelő:** A *Beállítások → Arduino könyvtárkezelő* menüben kereshetsz, telepíthetsz és eltávolíthatsz könyvtárakat, valamint elérheted az ajánlott blokkkészleteket.
* **További eszközök:** A *Beállítások → Eszközök* menüből érhető el a hardvertervező, a kijelzőtervező, a Wi-Fi OTA, az állapotgépek, a FreeRTOS-feladatok, a megszakítások és az időzítők.
* **Kódellenőrzés és feltöltés:** A program az Arduino CLI segítségével a háttérben fordít és tölt fel. A konzolon élőben követhető a folyamat, sikertelen vagy megszakított fordítás után a feltöltés nem indul el.