# Biztonságos animált Kép Webáruház (BKW)

## Bevezetés

### Általános leírás

A félév során egy open source alkalmazást kell elkészíteni csapatokban. A projekt célja a tanult módszerek alkalmazása a gyakorlatban, egy biztonságkritikus szoftver teljes tervezési, fejlesztési, és tesztelési folyamatának az elvégzése. Egy olyan online áruházat kell készíteni, amiben egyedi formátumú animált képeket lehet vásárolni, továbbiakban BKW (Biztonságos animált Kép Webáruház). A szoftvernek a CAFF (CrySyS Animated File Format) formátumot kell támogatnia. A teljes rendszer kell, hogy tartalmazzon egy HTTP(S) protokollon elérhető távoli szolgáltatást, valamint az ahhoz tartozó webes vagy mobil klienst.

Felhasznált formátumok:

- CAFF fájlformátum
  - tömörítés nélküli animációformátum
  - CIFF képek tárolására alkalmas
  - az animációhoz tartozó metaadatokat tárolja
- CIFF fájlformátum
  - tömörítés nélküli képformátum
  - pixel információkat tartalmaz
  - a képhez tartozó metaadatokat tárolja

Követelmények:

- Funkcionalitás
  - felhasználóknak kell tudni regisztrálni és belépni
  - felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
  - felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
  - a rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni
- Szerver oldali funkciókövetelmények
  - CAFF feldolgozási képesség
  - teljesítménymegfontolásokból C/C++ nyelven kell implementálni
  - feladat: a CAFF fájlból egy előnézet generálása a webshopban megjelenítéshez
- Kliens oldali követelmények
- vagy egy webes vagy iOS vagy Android implementáció

## Követelmények

### Funkcionális követelmények

A feladat leírásból csapatunk elkészítette a rendszerrel szemben támasztott funkcionális követelményeket. Célunk egy olyan több felhasználós rendszert készíteni, amely potenciális vásárlók számára lehetővé teszi, hogy animációkat adjanak el, vásároljanak, illetve megjegyzéseket fűzzenek azokhoz. Ezen felül az alkalmazást egy adminisztrátor felügyeli, akinek lehetősége van a feltöltött fájlok és megjegyzések moderálására.

Mivel ez egy több felhasználós alkalmazás, így a potenciális vásárlóknak először regisztrálni kell magát egy felhasználónév-jelszó párossal. Ehhez a rendszer egy regisztrációs és bejelentkezéses felületet biztosít.

Az adminisztrátor felhasználó nem minősül vásárlónak, illetve a vásárló nem tekinthető adminisztrátornak. Ez azt jelenti, hogy ha adminisztrátor a felhasználónk, akkor nem engedélyezettek számára azok a funkcionalitások, amiket egy vásárló megtehet és fordítva. Az adminisztrátori szerepkört a felhasználó „offline” módon szerezheti meg, tehát senki sem tud adminisztrátorként regisztrálni.

Bejelentkezés után, annak megfelelően, hogy a felhasználó vásárló vagy adminisztrátor szerepkörbe tartozik, megjelenik egy kezelői felület:

**Vásárlói oldalon található opciók:**

- Megtekintheti a feltöltött animációkat, amiket a rendszeren keresztül szeretne árulni.
  - Külön megtekintheti az egyes animációk metaadatait:
    - A tulajdonos felhasználóneve
    - A címe
    - A létrehozás dátuma
    - Hányan vásárolták meg
  - Megnézheti a animációhoz tartozó megjegyzéseket.
  - Amennyiben a animációt letiltották, úgy egy értesítés jelenik meg ezzel kapcsolatban.
- Megtekintheti azokat a animációkat, amiket az alkalmazáson keresztül vásárolt meg.
- Animációt tud feltölteni, amit később a rendszeren keresztül áruba tud bocsátani.
- Animációkat tud „megvásárolni”.
  - _A fizetési mechanika funkció nem része a feladatnak, így ez a tranzakciós folyamat a lehető legegyszerűbben értelmezendő._
- A megvásárolt animációt le tudja tölteni.
- Képes a rendszerben található animációk között keresni:
- Csak a le nem tiltott animációk között tud keresni.
- Amennyiben nem szűr az animáció nevére, úgy az összes elérhető animáció megjelenik.
- Hozzáfűzhet megjegyzéseket a animációkhoz.
  - Egy megjegyzéshez a következők tartoznak:
  - A kommentelő felhasználó neve
  - A komment létrehozásának ideje
  - Tartalma
  - Törölve lett vagy sem

**Adminisztrátori oldalon található opciók:**

- Megtekintheti azokat a animációkat, amiket az alkalmazáson keresztül árulnak a felhasználók
  - Megvizsgálhatja az egyes animációk metaadatait és a hozzájuk tartozó kommenteket.
- A animációkhoz tartozó megjegyzéseket moderálni tudja:
  - Az illetlen, provokatív, illetve etikátlan megjegyzéseket képes törölni.
- Képes animációkat moderálni:
  - A rendszeren keresztül árult, előírásoknak nem megfelelő animációkat le tudja tiltani, így azokat később a vásárlók már nem tudják megvenni.
    - Az animáció tiltása után a felhasználók nem látják majd a keresési találatok között.
    - Amennyiben az animációt egy felhasználó megvásárolta, az animáció továbbra is megjelenik a felhasználó megvásárolt animációi között.

Végezetül a funkcionális követelmények alapján elkészítettük a use case diagramokat:

![Vásárló use case diagram](images/customer_use_case.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Árba 1: Vásárlóhoz tartozó use case-ek

---

![Adminisztrátor use case diagram](images/admin_use_case.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Ábra 2: Adminisztrátorhoz tartozó use case-ek

### Biztonsági követelmények és célok

A funkcionális követelmények alapján felrajzoltuk a rendszer és környezetének kapcsolatát (ld. előző ábrák). A rendszert vásárlók és adminisztrátorok fogják használni. A tőlük érkező kérések potenciális veszélyt jelentenek, mivel azokat nem tudjuk kontrollálni. Ezt jelzi az ábrán a piros szaggatott vonal. A rendszer kétféle adatot tárol: egyrészt a rendszer felhasználásának szempontjából üzleti értéket képviselő CAFF fájlok adatait, másrészt pedig a felhasználók személyes adatait (felhasználónév, jelszó, jogosultságok). Ahhoz, hogy a vásárlók hozzáférjenek a saját animációikhoz, a rendszernek össze kell tudnia kötni a vásárlókat és az animációkat.

![Rendszer és környezete](images/rendszer_kornyezete.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Ábra 3: A rendszer és környezete

A fenti megfontolások alapján megfogalmazott biztonsági követelmények:

1. Bizalmasság:
   - A felhasználó felhasználónév-jelszó párosát csak az adott felhasználó ismerheti. Ennek megismerése még az adminisztrátor számára sem megengedett.
   - A vásárló által feltöltött animációk nézetét (,,Feltöltéseim”) csak a feltöltő felhasználó érheti el.
   - A vásárló által megvásárolt animációk nézetét (,,Galériám”) csak a vásárló érheti el.
   - A felhasználó csak a saját maga által vásárolt animációkat töltheti le.
   - A rendszer semmilyen formában nem fedheti fel más vásárlók előtt, hogy egy adott vásárló melyik animációkat vásárolta meg.
   - Az összes feltöltött animációt a felhasználók megtekinthetik (“Animáció böngésző”)
2. Integritás:
   - A vásárlók csak a saját galériájukba vásárolhatnak animációkat.
   - Animációhoz fűzött megjegyzést csak az adminisztrátorok törölhetnek. Számukra moderálás céljából ezt meg kell engedni.
   - Animációkat senki nem törölhet a rendszerből.
   - Animációkat letiltani csak az adminisztrátorok tudnak.
   - A rendszerben csak valid CAFF fájlokat lehet tárolni.
3. Elérhetőség:
   - Csak azokat az animációkat lehet megvásárolni, amelyeket az adminisztrátor nem tiltott le.
   - Csak azokat az animációkat lehet letölteni, amelyeket az adminisztrátor nem tiltott le (és a vásárló megvásárolt - ld. Bizalmasság).
4. Autentikáció:
   - A felhasználók a rendszert csak bejelentkezés után használhatják.
   - Regisztrációval bárki számára engedélyezett vásárlói fiók létrehozása.
5. Autorizáció:
   - Az animációkhoz fűzött megjegyzések törlése, illetve az animációk letiltása adminisztrátori szerepkörhöz kötött tevékenység.
   - Az animációk feltöltése, letöltése, valamint a megjegyzések írása vásárlói szerepkörhöz kötött tevékenység.
6. Auditálás:
   - A vásárlók tevékenységét naplózni kell.
   - Az adminisztrátorok tevékenységét naplózni kell.

A következő biztonsági célokat a fenti követelmények alapján határoztuk meg:

- A felhasználói adatok biztonságos tárolása (különös tekintettel a jelszavakra).
- Vásárlói és adminisztrátori szerepkörök elkülönítése.
- Az adminisztrátorok és a vásárlók tevékenységének naplózása.
- Felhasználók egyértelmű azonosíthatósága a kérések kiszolgálásakor.
- A feltöltött CAFF fájlok érvényességének biztosítása (validációja).

### Threat assessment

A threat assessment során azonosítottuk a rendszerben megjelenő asseteket, és az azokat fenyegető veszélyeket. Az assetek azonosítása céljából iteratív módon elemeztük a rendszer use case-eit, és figyelembe vettük annak biztonsági követelményeit is.

**Assetek megállapítása**

A funkcionális és biztonsági követelmények tisztázása után pontosítottuk a kezdeti adatfolyam diagramot (Ábra 3), és részleteztük a rendszer komponenseit. A rendszerben az asseteket három kategóriába soroltuk:

- Fizikai assetek (szervergép),
- Emberi assetek (vásárlók és adminisztrátorok),
- Logikai assetek (hitelesítési adatok és minden feltöltött adat, mely az animációkat és a megjegyzéseket foglalja magában)

Miután megvizsgáltuk a use case-eket, megállapítottuk a rendszer megvalósításához szükséges asseteket. Az emberi asset az egyes use case-ekben megjelenő felhasználót jelenti, azaz a vásárlót, vagy az adminisztrátort.

Ami a fizikai asseteket illeti, a rendszer futtatásához és üzemeltetéséhez szükség lesz a szervergépre, illetve a távoli elérést biztosító eszközökre.

Végül a logikai assetek meghatározásához megterveztük a use case-ek megvalósításához szükséges adatfolyamot (ld. Ábra 4).

![Adatfolyam diagram](images/adatfolyam.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Ábra 4: A rendszer adatfolyam ábrája

A rendszer funkcióit csak regisztráció és bejelentkezés után tudják elérni a felhasználók, ennek érdekében egy autentikációs komponens kerül megvalósításra. Ez a komponens a felhasználói adatokat elkéri a felhasználói adatbázisból, vagy éppen új adatokat ír az adatbázisba.

A az animált feldolgozását egy különálló natív komponens végzi el, melyet a felhasználóknak el kell érniük.

A rendszer által biztosított funkciókat, amelyek az animációkhoz és megjegyzésekhez köthetőek (nyers animáció kérése/feltöltése, animáció vásárlása/letiltása, megjegyzés hozzáfűzése/törlése), az animáció kezelő komponens valósítja meg. Ennek a komponensnek interakcióba kell kerülnie az adatbázissal, ahol az animációk és azok metaadatai tárolódnak. Az előbb említett tevékenységek mindegyike szerepkörhöz kötött, ezért a rendszerben megvalósítunk egy hozzáférési komponenst, amely az adott tevékenységet engedélyezi, vagy éppen megtiltja azt.

**Támadó modell kidolgozása**

Az assetek megállapítása után megfontoltuk, hogy milyen gyengeségeik lehetnek, illetve milyen veszélyek leselkedhetnek rájuk. Ehhez összeszedtük a lehetséges támadási szcenáriókat, tehát az abuse case-eket:

- Egy be nem jelentkezett személy megpróbálja elérni a rendszer funkcióit
- Egy vásárló megpróbál
  - Letölteni egy általa nem megvásárolt animációt
  - Letiltani egy animációt
  - Törölni egy megjegyzést
  - Megnézni egy másik vásárló által megvásárolt animációkat
  - Megvenni egy másik vásárló nevében egy animációt
  - Feltölteni egy másik vásárló nevében egy animációt
- Egy adminisztrátor megpróbál
  - Letölteni vagy feltölteni egy animációt
  - Új megjegyzést hozzáfűzni
  - Megnézni egy vásárló által megvásárolt animációt

Végül meg kellett fontolnunk azt is, hogy a hamisítás ellen milyen módon készítjük fel a rendszert. Ez jelentheti azt, hogy egy általunk nem kívánt személy a hálózati csomagokban utazó kéréseket és válaszokat módosíthatja, ennek elkerülésére a titkosított HTTP protokollt (HTTPS) alkalmazzuk.

### Szükséges biztonsági funkcionalitások

Annak érdekében, hogy a korábban definiált biztonsági követelményeknek megfeleljen az elkészített rendszer, számos, különféle biztonsági funkcionalitást kell megtervezni, megvalósítani és tesztelni.

A rendszer használatához szükséges az autentikáció megvalósítása, amely felhasználónév és jelszó alapon fog működni, tekintve, hogy a felhasználók böngésző segítségével használják majd a rendszert. A felhasználó nevekkel szemben megköveteljük az egész rendszeren vett egyediséget. A jelszónak minimum 8 karakterből kell állnia, tartalmaznia kell legalább hármat a következő csoportok közül: szám, kis- és nagybetű, speciális karakterek. A jelszavakat a rendszer hashelve fogja tárolni, amelyhez az argon2 algoritmust alkalmazza.

A rendszer az animációk feltöltésénél mindig ellenőrizni fogja, hogy a feltöltött CAFF fájl helyes-e, ezt a validációt a parser segítségével végzi el. A fájlok szerveren való tárolásánál a rendszer nem fog más, egyéb biztonsági mechanizmust (például titkosítás) használni.

A korábban definiált use-case-ek alapján a rendszer felhasználóit két szerepkörbe oszthatjuk: vásárló és adminisztrátor. Ezen csoportok bevezetésével és alkalmazásával egy szerepkör alapú hozzáférés szabályozást valósítunk meg, így az egyes műveletek a rendszerben csak bizonyos szerepkörbe tartozó felhasználók számára válnak elérhetővé.

## Architektúra tervek

A funkcionális és biztonsági követelmények alapján elkészítettük a rendszer strukturális és viselkedési terveit, amelyeket az alábbi diagramokon fejtettünk ki.

### A rendszer struktúrája

![A rendszer kiterjesztett komponens diagram-ja](images/extended_component.png)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Ábra 5: A rendszer kiterjesztett komponens diagram-ja

A rendszerünk számos komponensből áll, amelyeket az 5. ábra szemléltet egy komponens diagram formájában. A felhasználóknak összesen 10 interfész áll rendelkezésükre a rendszerrel való interakciók lebonyolítására:

- Regisztráció: Ezen az interfészen tudnak a még nem regisztrált felhasználók új fiókot létrehozni maguknak.
- Bejelentkezés: Ezen az interfészen keresztül tudnak a felhasználók bejelentkezni a szolgáltatásba.
- Animáció feltöltése: Ezen az interfészen keresztül tudnak a felhasználók animációt feltölteni a webáruházba.
- Animáció megtekintése: Ezen az interfészen keresztül tudják a felhasználók az animációkat megtekinteni.
- Animáció letöltése: Ezen az interfészen keresztül tudnak a felhasználók korábban megvásárolt animációt letölteni a saját eszközükre.
- Animáció keresése: Ezen az interfészen keresztül tudnak a felhasználók animációkra rákeresni.
- Animáció letiltása: Ezen az interfészen keresztül tudják az adminisztrátorok letiltani az egyes animációkat.
- Animáció megvétele: Ezen az interfészen keresztül tudnak a felhasználók animációkat megvásárolni, és ezzel a saját gyűjteményükhöz adni azokat.
- Megjegyzés hozzáfűzése: Ezen az interfészen keresztül tudnak a felhasználók a animációkhoz új megjegyzést írni.
- Megjegyzés törlése: Ezen az interfészen keresztül tud az adminisztrátor megjegyzést törölni.

A felhasználókhoz és az autentikációhoz tartozó adatokat a felhasználói adatbázisban fogjuk tárolni. Ezen adatok kezeléséhez a “Felhasználói Adatkezelő” nevű logikai komponenst fogja használni a rendszer. Hasonló módon, az animációkat az “Animáció Adatbázisban” tároljuk, illetve az “Animáció Kezelő” nevű logikai komponensen keresztül érjük el. Az “Animáció Kezelő” komponensnek az általa megvalósított műveletek elvégzéséhez szüksége van különféle felhasználói adatokra, mint például a felhasználói azonosítók, illetve, hogy az adott műveletet végrehajtó felhasználó milyen szerepkörbe tartozik. Ezen információk megszerzéséhez dedikált interfészt hoztunk létre az “Animáció Kezelő” és a “Felhasználói adatkezelő” komponensek közé. A két adatkezelő komponens külön gondoskodik az általuk végrehajtott tevékenységek naplóba mentéséről.

A komponens diagramot továbbá kiegészítettük a biztonsági követelmények megjelenítésével, felhasználva az UMLsec kiterjesztést. A rendszerben kritikus szerepet betöltő komponenseket, erőforrásokat (adatbázisok, napló) `<<critical>> ` sztereotípiával jelöltük. Az adatbázisoknál tagged value-kal jeleztük, hogy pontosan mely szempontok a leginkább fontosak. Az erőforrásokat felhasználó komponensek dependenciáin is jelöltük a felhasználás során biztosítandó biztonsági követelményeket. A külvilág számára elérhető interfészeken tagged value-kkel jeleztük, hogy az interfészeket megvalósító komponenseknek mely rendszer aspektusok védelmét kell biztosítani.

### A rendszer viselkedése

A rendszer viselkedésének megtervezésekor egy-egy informális szekvencia diagramot készítettünk az adatfolyam diagramból kiindulva.

![Registration](images/registration.svg)

---

![Login](images/login.svg)

---

![Is user logged in?](images/logged_in.svg)

---

![Is user entitled?](images/entitled.svg)

---

![Buy animation](images/anim_buy.svg)

---

![Disable animation](images/anim_disable.svg)

---

![Download animation](images/anim_download.svg)

---

![Look at an animation](images/anim_buy.svg)

---

![Search in the animations](images/anim_search.svg)

---

![Upload an animation](images/anim_upload.svg)

---

![Delete a comment](images/comment_delete.svg)

## Tesztelési tervek

Az alkalmazás megfelelő tesztelése elengedhetetlen a biztonsági és a funkcionális követelmények validálása céljából. Ehhez egyaránt fogunk használni statikus és dinamikus tesztelést támogató eszközöket.

Statikus ellenőrzőként a SonarQube és az ESLint eszközöket alkalmazzuk majd. A SonarQube-ot érdemes egy felhőben hosztolni, hogy követni tudja a forráskód változását, így az ingyenesen használható SonarCloudot fogjuk használni. Hogy a SonarQube adta hibákat hamarabb ki tudjuk szűrni, lehetőség szerint SonarLintet is használunk a megfelelő IDE-be integrálva. Az ESLint ellenőrzőt pedig a TypeScript kód elemzésére használjuk majd, a CI-be integrálva. Ezek segítségével mind az esetleges “bad practice”-eket, mind a biztonsági hibákat ki tudjuk szűrni.

A szoftvert dinamikusan is fogjuk tesztelni: unit teszteket készítünk, hogy a backenden elkészült funkcionalitásokat és logikát ellenőrizzük. A natív komponenshez pedig a memóriaszivárgások kiszűrése érdekében Valgrindet használunk. A robosztusság érdekében AFL fuzzing toolt is alkalmazunk majd.

## Felhasznált technológiák

A CFF parser komponenst a feladatkiírás követelményei szerint C/C++ nyelven lesz implementálva.

Az autentikációs és alkalmazás szerver a tipikus n-rétegű architektúrát követi:

- backend rendszer megalkotásához .NET Core 3.1 keretrendszer fogunk használni C# nyelven
- Adatbázis réteg:
  - Microsoft SQL Server (MSSQL)
- Adatelérési réteg:
  - EF Core
- Üzleti logikai
  - ASP.NET Core
- API réteg
  - Web API (beépítve az ASP.NET Core-ba)
  - A szerver-kliens kommunikációt REST architektúra stílussal készítjük el.

A megjelenítési réteget egy standalone webes alkalmazás valósítja meg, amit TypeScript nyelven implementálunk, alkalmazva a React UI könyvtárat.
