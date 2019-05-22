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
A vezérlő felület, valamint a hozzá szükséges egyéb kódok a kódgenerálás folyamatában jön létre. Ezután futtatható a szimuláció a ... elindításával. Indítás után egy grafikus felület jelenik meg a kényernyőn. Ebben az ablak bal oldalán találhatóak az állapotgépeknek a felhasználó által is beadható események. Ettől jobbra a szimulált rendszerben résztvevő komponensek egymás alatt. <br>
A komponensek adatai három részre oszthatóak, megjelennek a komponens lehetséges bemeneti eseményei, a komponens lehetséges kimeneti eseményei, valamint a komponens állapotai. A komponens állapotainál a szimuláció futásának indítása után jelölve van az éppen aktuális állapot.
</p>