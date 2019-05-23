# Gamma szimulátor
### Az eszközről

<p align="justify">
A tanszéken fejlesztett <a href="https://inf.mit.bme.hu/node/6028">Gamma keretrendszer</a>ben a felhasználónak lehetősége nyílik több komponensből álló állapotgép rendszer modellezésére. A keretrendszerben Yakindu állapotgépek segítségével modellezhetünk rendszereket, majd a Gamma specifikus fájlok elkészítésével és generálásával tudjuk elkészíteni a teljes rendszer modelljét. A modellezés mellett a keretrendszer a kódgenerálást is támogatja. 
</p>
<p align="justify">
A modellezés egy pontján felmerülhet az igény, hogy a rendszer szimulálható, debuggolható legyen, hiszen ez egy fontos pontja a modellezésnek. Ezen igény kielégítésére készül a Gamma keretrendszerhez egy vezérlő.
A szimuláció során felhasználásra kerül a Gamma keretrendszer által generált Java kód, valamint a Yakindu állapotgépek kódja is. Ezek mellett, kiegészítésképp generálódik a vezérlő felület, aminek segítségével a felhasználó meg tudja tekinteni egy grafikus nézetben az állapotgép komponensek együttes működését.
</p>

### Szimulátor használata

<p align="justify">
A vezérlő felület, valamint a hozzá szükséges egyéb kódok a kódgenerálás folyamatában jön létre. Ezután futtatható a szimuláció a LogControll elindításával. Indítás után egy grafikus felület jelenik meg a kényernyőn. Ebben az ablak bal oldalán találhatóak az állapotgépeknek a felhasználó által is beadható események.
</p>

![](https://github.com/stefijuhasz/gamma-simulation/blob/master/uc.png)

<p align="justify">
Ettől jobbra a szimulált rendszerben résztvevő komponensek egymás alatt. A komponensek adatainak megjelenítése három részre oszthat. Megjelennek a felületen a komponens lehetséges bemeneti eseményei, a komponens lehetséges kimeneti eseményei, valamint a komponens állapotai. A komponens állapotainál a szimuláció futásának indítása után jelölve van az éppen aktuális állapot. Ez a rész azt ablaknak egy görgethető felülete, amennyiben nem fér ne ki az összes résztvevő komponens görgetéssel meg lehet azokat is tekinteni.
</p>

![](https://github.com/stefijuhasz/gamma-simulation/blob/master/comp.png)

<p align="justify">
A fentebb említett felhasználói eseményeket, valamint komponenseket tartalmazó rész alatt található egy szöveges rész, ami a log üzenetek megjelenítésére alkalmas. Itt derül ki a felhasználó számára, hogy éppen milyen üzenet vagy üzenetek feldolgozása történt meg, tehát, hogy minek a hatását láthatja fentebb a komponensek állapotainak változásakor.
</p>

![](https://github.com/stefijuhasz/gamma-simulation/blob/master/log.png)

<p align="justify">
A szöveges rész alatt három pont található, amikkel a futtatás lehet vezérelni. A Start gombbal indítható a futtatás, ekkor történik meg az inicializálás és az eddig nem látható komponens információk kitöltésre kerülnek. A Continue gomb segítségével léptethetünk egyet a futáson. Ekkor minden komponensnél megtörténik a saját listájában első helyen szereplő üzenet feldolgozása, ha van üzenet a listában. A feldolgozás után megjelenik a log üzenet a felület erre szolgáló részén és a komponensek állapotai is frissülnek. A harmadik gombbal, a Stoppal leállítható a futtatás, ekkor a szimuláció leállása mellett az ablak is bezárul. Ezek mellett a felületen megjelennek a fentebb említett felhasználó által is beadható események gombjai. Ezek használatakor gombnyomás után a megfelelő komponens üzenetsorába bekerül a felhasználó által használt üzenet, majd ha a sorban az következik akkor feldolgozásra kerül. Amikor ezeket a gombokat használjuk minden esetben Continue gombot kell nyomni a tovább léptetetéshez.
</p>

![](https://github.com/stefijuhasz/gamma-simulation/blob/master/cont.png)