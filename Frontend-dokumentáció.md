A rendszerhez egy klasszikus webes kliens készítettünk, amely a backend által nyújtott API-n keresztül képes a felhsználó számára elérhetővé tenni a webshop funkcióit, szem előtt tartva a felhasználó adatainak biztonságát. Ebben a dokumentumban a frontend fejlesztői szempontból fontos aspektusait foglaljuk össze röviden.

## Felhasznált technológiák

A kliens **typescript**ben íródott, a **React.js** frontend könyvtár felhasználásával. A fejlesztés során erősen támaszkodtunk az **Ant Design** UI könyvtárban található React komponensekre, az oldal megjelenésében ez erősen tükröződik. A HTTP üzenetek lebonyolítására az **axios** javascript könyvtárat használtuk.

## Állapotkezelés

Fontos volt, hogy a frontend állapota mindig konzisztens legyen, a komponensek számára minden információ egy biztos forrásból származzon (_single source of truth_). Ehhez két, a React kontextusában népszerű és a fenti célnak egyaránt megfelelő lehetőséget mérlegeltünk: a Reduxot és a Context API-t. A Context API-t választottuk, mivel ez kevesebb többlet kódot és komplexitást hoz a rendszerbe (és a projekt kis mérete miatt a Redux használata nem indokolt).

A frontendnek kétféle állapotát tartjuk számon: a felhasználóval kapcsolatos állapotot és a webshop tartalmával kapcsolatos állapotot (`SecureImageWebshop/src/Web/BKW.Web/App/src/context` mappa fájljai). Ezeknek az alkalmazás minden komponenséből való elérhetőségéről egy-egy provider gondoskodik. Az állapotot a komponensek közvetlenül megváltoztatni nem tudják, helyette meghatározott akciókat definiáltunk, amelyeket meghívhatnak. Ezek az akciók olyan mellékhatásmentes (_pure_) függvények, amelyek hatására egy új állapot lép életbe. Mindenfajta kommunikáció a backenddel, illetve a felhasználó adatainak (JWT token) kezelése is ilyen akcióként van definiálva (pl. `login`, `logout`).

## Felhasználói adatok

A felhasználó bejelentkeztetése a Login nézetben történik a felhasználónév és a jelszó megadásával. A frontend a megadott adatokat elküldi a backendnek JSON formátumban, és ha a backenden sikeres az autentikáció, akkor egy, a felhasználó számára generált és a backend szerver titkos kulcsával aláírt JWT tokent küld vissza. Ha az autentikáció sikertelen, a backend válasza `HTTP 401 Unauthorized`, és a felhasználónak újra kell próbálkoznia.  
Sikeres autentikáció esetén a kapott JWT tokent az axios HTTP kérésekhez alapértelmezett `Authorization` headerként hozzáadjuk, innentől kezdve pedig minden HTTP kéréshez mellékelve elküldjük a backend számára. A token kizárólag az alkalmazás memóriájában kerül eltárolásra, ezzel elejét vettük a CSRF és az XSS támadásoknak.  
A HTTP `Authorization` header beállítására kizárólag a [`login`](https://github.com/Computer-Security-HW-TheITSecCrowd/SecureImageWebshop/blob/2ee850e6b15fd7ff611626ec43ab467c10e9df0e/src/Web/BKW.Web/App/src/context/auth/AuthState.tsx#L68) akció használatával van lehetőség, ezt az akciót pedig csak a Login komponens használja.  
A kijelentkezés menü kiválasztásával végrehajtódik a [`logout`](https://github.com/Computer-Security-HW-TheITSecCrowd/SecureImageWebshop/blob/2ee850e6b15fd7ff611626ec43ab467c10e9df0e/src/Web/BKW.Web/App/src/context/auth/AuthState.tsx#L93) akció, ami kitörli a JWT tokent az axios alapértelmezett headerjei közül. A `logout` akció hatására egyúttal alaphelyzetbe állítódik a webshoppal kapcsolatos állapot is (pl. kiválasztott kép, feltöltések állapota, saját képek galériája, stb.).

A rendszer kikényszeríti a felhasználótól az erős jelszó választását regisztráció során. A backend validációját a frontend validációja megelőzi, és gépelés közben visszajelzést ad a jelszó erősségével (elfogadhatóságával) kapcsolatban. A jelszó kliensoldali validációját reguláris kifejezések segítségével implementáltuk.