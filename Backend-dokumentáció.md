A webáruház backend komponense egy **ASP.NET Core 3.1** alapú alkalmazás, mely megvalósítja a rendszerhez kapcsolódó üzleti logikát, API-t biztosít a kliens számára, és interakcióba lép a parser komponenssel. Az alkalmazásban használt entitások (pl.: animáció, komment) adatainak tárolása az adatbázisban történik, mellyel való kényelmesebb kommunikáció érdekében az **Entity Framework Core** nyújtott segítséget.

# Biztonsági megfontolások

## Felhasználókezelés
A felhasználó kezelése a keretrendszer által nyújtotta **IdentityUser** segítségével történt. Az alkalmazás felhasználóját megvalósító osztály ebből az osztályból származik le. Ez többek között azért hasznos, mert biztosít fontos tulajdonságokat, amikkel egy felhasználónak rendelkeznie kell. A jelszó biztonságos tárolása a specifikációban is említett **argon2** algoritmus segítségével valósult meg, ehhez a következő implementációt használtuk fel: https://github.com/mheyman/Isopoh.Cryptography.Argon2.
## Autorizáció
Az API endpointokat le kell védeni aszerint, hogy milyen felhasználók vehetik igénybe azokat. Természetesen a kérés küldője érvényes JWT-vel kell, hogy rendelkezzen (amit a kérés header-jébe ágyaz), emellett azonban endpoint-tól függően a megfelelő szerepkörben kell lennie. Ehhez úgynevezett policy-ket kellett megfogalmazni:
```
options.AddPolicy("Admin", policy => policy.RequireClaim("Role", "Admin"));
options.AddPolicy("Customer", policy => policy.RequireClaim("Role", "Customer"));
```
A policy-ket felhasználva például egy csak adminisztrátorok számára igénybe vehető endpoint-ot a következő módon lehet levédeni:
```
[Authorize(Policy = "Admin")]
```
## Animáció validálása
Fontos szempont volt, hogy feltöltéskor validáljuk a feltölteni kívánt animációt. Ez a parser komponens erre való függvényének meghívásával érhető el. Ha ezen a validáláson sikeresen átesik az animáció, akkor elmenthető a szerver könyvtár struktúrájában mind a feltöltött fájl, mind az abból parszolt kép, ami egy PNG típusú képet jelent.

Fontos még megjegyezni azt is, hogy a parser komponens a rendszeren kívülről nem érhető el, csak a backend komponens éri el gRPC segítségével.
