# Honeypot generátor alkalmazás felhasználói tevékenységek moduljának implementálása

A honeypot (magyarul: mézescsupor) egy elterjedt biztonsági mechanizmus informatikai rendszerek védelmére. Lényegében egy olyan szimulált szerver, vagy komplett számítógépes hálózat, amely egy valós rendszernek, vagy egy valós rendszer egy részének látszik kívülről. Célja, hogy illetéktelen hozzáférés esetén biztonságos környezetben megfigyelhessük a támadói tevékenységet, ezáltal előre felkészülhessünk éles támadásra, vagy a támadó által hátrahagyott nyomokból következtethessünk annak hollétére.

Probléma, hogy a valódi számítógépes rendszerek több szempontból összetettek (konfiguráció, alkalmazások, felhasználói tevékenység), ezért ezekhez hasonló, komplex honeypotokat hosszadalmas összeállítani. Ezen probléma kiküszöbölésére készül egy modell-vezérelt honeypot generátor alkalmazás egy önálló labor téma keretében, melynek a felhasználói tevékenységek modulját mi készítjük el. A kész alkalmazás képes lesz komplett honeypot rendszerek előállítására valós felhasználói tevékenységek szimulációjával.

## A felhasználói tevékenységek modul
Az alkalamzás alapvetően három fő modulból (modellek és a hozzájuk tartozó egyéb alkalmazások) épül fel: Felső szinten a hálózati infrastruktúra, a szoftver, és a felhasználók illetve azok tevékenységeinek modelljeire építünk. Mi ezek közül az utóbbi kettőt (???) fogjuk elkészíteni. A felhasználói modell tartalmazni fog tevékenység profilokat, amelyek alkalmazások, weboldalak megnyitását, használatát írják le. Kód szinten ezt a SikuliX nevű Java függvénykönyvtár segítségével implementáljuk.
Feladatok:
* **Jólformáltsági kényszerekhez definiálunk a modellen.**
* Amennyiben szükséges M2M transzformációt végzünk a három fő modellen, hogy olyan formára hozzuk, amiből lehetséges és kényelmes kódot generálni.
* **Készítünk egy kódgenerátort a felhasználói tevékenységek szimulációjához**
* **Elkészítjük a szöveges konkrét szintaxisát a modellező nyelvnek.**
* Opcionálisan grafikus konkrét szintaxist is implementálunk

## Példa
Létrehozzuk Aladárt és Bélát, akik a már létrehozott számítógépes infrastruktúra (honeypot)  valamely gépén lesznek felhasználók. Aladárhoz és Bélához felhasználói profilokat rendelünk, melyek leírják a tevékenységüket. A kódgenerátor a modellből SikuliX segítségével Java kódot generált, melyet futtatva, a számítógépen valóban végrehajtódnak az interakciók. (Maga az infrastruktúra bármiben valódi, vagy utánzat az egész? Ez a rész még nem pontos) 