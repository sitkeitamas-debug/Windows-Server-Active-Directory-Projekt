# Windows Server & Active Directory – Projekt

Ez a repository egy teljes körű Windows Server és Windows 10 kliens tartományi környezet kiépítését és konfigurálását dokumentálja.

## Hálózati topológia és alapadatok

* **Tartománynév:** `MODULZARO.LOCAL`
* **Tartományvezérlő (DC):** `VIZSGA` (`192.168.10.1/24` – belső hálózat, második hálózati kártya az internetmegosztáshoz/NAT-hoz)
* **Kliens munkaállomás:** `Win-10` (DHCP-n keresztül kapott dinamikus IP-cím a `192.168.10.20–192.168.10.50` tartományból)

---

## Megvalósított feladatok és képernyőképek

### 1. Szerver alapkonfiguráció, hálózat és lemezkezelés
* A szerver számítógépneve `VIZSGA`, belső interfésze statikus `192.168.10.1` IP-címmel konfigurálva, kiegészítve egy második hálózati kártyával a kliens interneteléréséhez.
* A háttértár particionálása: `20 GB`-os, NTFS fájlrendszerű `ADATOK (E:)` kötet létrehozása.

![Szerver IP és hálózati kártyák](Server%20beállításai.png)
![Szerver hálózati kapcsolatok](Szerver%20Hálózati%20kártyák.png)
![Lemezkezelés](Meghajtó%20felosztása.png)

### 2. Active Directory DS, AD Lomtár és DHCP
* `MODULZARO.LOCAL` tartomány telepítése legmagasabb működési szinten, Active Directory Lomtár (Recycle Bin) aktiválása.
* DHCP hatókör beállítása (`192.168.10.20` – `192.168.10.50`), a `192.168.10.44`-es cím kizárásával.

![Active Directory](Active%20Directory.png)
![AD Lomtár](Bekapcsolt%20lomtár.png)
![DHCP beállítások](DHCP%20beállítások.png)

### 3. Szervezeti egységek, felhasználók és belépési korlátozások
* `IRODA` OU és benne a globális hatókörű `PENZUGY` biztonsági csoport létrehozása.
* Felhasználók (`dolgos.ferenc`, `szigoru.maria`) létrehozása: nem módosítható, soha le nem járó jelszóval, valamint hétköznap 9:00–17:00 közötti bejelentkezési időkorláttal.

![IRODA OU és felhasználók](Organization%20Unit.png)
![Bejelentkezési időkorlát](Bejelentkezési%20időkorlát.png)

### 4. Fájlszerver, Home könyvtárak és FSRM kvóták
* `E:\IRODA\PENZUGY` mappastruktúra kialakítása, hálózati megosztás és `H:` meghajtóként történő automatikus felcsatolás.
* File Server Resource Manager (FSRM) segítségével `300 MB`-os **Hard** kvóta és `IRODA` sablon alkalmazása a felhasználói mappákra.

![Kvóta limitek](Kvóta%20limitek.png)

### 5. Csoportházirendek (GPO) és kliens oldali ellenőrzés
* Jelszóházirend módosítása (minimum 4 karakteres hossz, komplexitási követelmény kikapcsolva).
* `E:\MUNKA` mappa megosztása és felcsatolása `M:` meghajtóként a pénzügyes dolgozók számára csoportházirenddel.
* Kliens tartományba léptetése, hálózati meghajtók ellenőrzése és internetkapcsolat tesztelése.

![GPO jelszóházirend](GPO%20jelszóházirend%20beállítása.png)
![GPO meghajtó felcsatolás](Mappa%20felcsatolása%20GPO-val.png)
![Kliens tartományi adatok](Kliens%20tartományi%20beállításai.png)
![Kliens meghajtók](Felcsatolt%20meghajtók.png)
![Kliens internet elérés](Kliens%20internet%20elérése.png)
