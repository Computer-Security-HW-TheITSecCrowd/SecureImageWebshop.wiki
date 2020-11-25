# Caff Parser



## Készítették 

Fónad Péter Csaba (@FP5i)

Szalai Dávid (@Sydnikat)


## Tesztelés

Az *Parser* megfelelő tesztelése elengedhetetlen a biztonsági és a funkcionális követelmények validálása céljából. Ehhez egyaránt használtunk statikus és dinamikus tesztelést támogató eszközöket.

A natív komponens tesztelése nem a második fázisban történt, mivel a beadási információkból számunkra nem következett, hogy ezeket is akkor kellett volna elkészítenünk.

### SonarCloud

A kód statikus ellenőrzésére SonarQube eszközt alkalmaztuk. Azonban a SonarQube-ot érdems felhőben hosztolni, mert így könnyebben tudja követni a forráskód változásait. Ezért mi a SonarCloud-ot használtuk, amely egy ingyenesen használható tool.

[![sonarcloud](images/sonarcloud.svg)](https://sonarcloud.io/dashboard?id=Computer-Security-HW-TheITSecCrowd_SecureImageWebshop)

### Valgrind

A *Parser* komponensen memóriaszivárgások detektálására a ***Valgrind** tool*-t használtuk a következő paraméterezéssel:

``` 
valgrind --leak-check=full \
         --show-leak-kinds=all \
         --track-origins=yes \
         --verbose 
```

Az eredményt egy fájlba mentettük ki, aminek az érdekesebb részeit kiemeltem:
```
==22499== Memcheck, a memory error detector
==22499== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==22499== Using Valgrind-3.13.0 and LibVEX; rerun with -h for copyright info
==22499== Command: ./parser ./inputs/2.caff
==22499== Parent PID: 1206
==22499== 
--22499-- 
--22499-- Valgrind options:
--22499--    --leak-check=full
--22499--    --show-leak-kinds=all
--22499--    --track-origins=yes
--22499--    --verbose
--22499--    --log-file=valgrind-out.txt
--22499-- Contents of /proc/version:
--22499--   Linux version 4.19.128-microsoft-standard (oe-user@oe-host) (gcc version 8.2.0 (GCC)) #1 SMP Tue Jun 23 12:58:10 UTC 2020
--22499-- 
--22499-- Arch and hwcaps: AMD64, LittleEndian, amd64-cx16-lzcnt-rdtscp-sse3-avx-avx2-bmi
--22499-- Page sizes: currently 4096, max supported 4096
--22499-- Valgrind library directory: /usr/lib/valgrind

... 

--22499-- REDIR: 0x54749c0 (libc.so.6:free) redirected to 0x4c30cd0 (free)
--22499-- REDIR: 0x556bd20 (libc.so.6:__mempcpy_avx_unaligned_erms) redirected to 0x4c37130 (mempcpy)
==22499== 
==22499== HEAP SUMMARY:
==22499==     in use at exit: 0 bytes in 0 blocks
==22499==   total heap usage: 8,004,458 allocs, 8,004,458 frees, 99,596,754 bytes allocated
==22499== 
==22499== All heap blocks were freed -- no leaks are possible
==22499== 
==22499== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
==22499== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

### AFL Fuzzer

A *Parser* komponenst egy másik dinamikus tesztelés alá vetettük, amivel a robosztusságát szerettük volna megvizsgálni, ehhez pedig az ***AFL fuzzer** tool*-t használtuk.

Azonban ahhoz, hogy az *AFL*-t tudjuk alkalmazni a kapott tesztbemenetekre, az *AFL* eszköz forráskódját át kellett írni, azon belül is a *config.h* fájt:
 - Először is a bemeneti fájl maximum méretét kellett megnövelni 1 MB-ról, ugyanis a legkisebb tesztfájl mérete ~4 MB volt.
 - Másodszor pedig át kellett írni a bemeneti fájl eldobására becsült időkeretet, ezzel megakadályozva, hogy egy jelentősen nagyobb fájl beolvasása közben ne *timeout*-oljon a *fuzzer*.
 
 Ezek után pedig az újra fordított *fuzzer*-rel lefuttatuk a natív komponenst. Itt látható, hogy az alkalmazást több, mint 7 órán át futtatuk:
 
 ![](images/afl.png)
 
 *Megjegyzés*: A *unique hang*-ek valószínúleg azért történtek, mert a bemeneti fájlok mérete meglehetősen nagy volt és az *ALF* indításakor a teszt időkorlátját nem módosítottuk (nem állítottuk a ```-t``` paramétert) az alapértelmezett 1 másodpercről. Így, ha a teszt több, mint 1 másodpercig tartott, akkor az *fuzzer* leállította a tesztet (az indoklást az *AFL* [oldalán](https://github.com/google/AFL#7-interpreting-output) található információból állapítottuk meg).

## Változtatások a kódban

A második fázisban elkészült a natív komponens forráskódja, azonban a különböző tesztelések során találtunk néhány hibát a kódban, amit csak a második fázis határideje után tudtunk javítani. Továbbá, maga a forráskód és a *makefile* még nem volt elegendő, hogy fel tudjuk használni a *Parser*-t az alkalamzásunkban. Ezért elengedhetetlen volt, hogy kiépítsünk valamilyen kommunikációt ezzel a komponenssel. 

### Függvények kiszervezése és bugok javítása

A natív komponens fázisban elkészített forráskódot a jobb átláthatóság és a kényelmesebb kezelés érdekében külön *.hpp* fájlokra bontottuk szét. Ezen felül a *fuzzer* által talált bugokat is javítottuk:
- Az egyik probléma a string és int típusok *parse*-olásánál volt, ahol elfelejtettük ellenőrizni, hogy a foglalandó méret nem nagyobb-e alapból, mint az egész adat mérete.
- A másik hibánk a *noexcept* kulcsó hibás használata miatt adódott. Nem fordítottunk ugyanis figyelmet a kivétel kaszkádos hatására. Mivel olyan függvényben keletkezett kivétel, amit később egy *noexcept*-tel jelölt függvényben hívtunk meg, így az általunk dobott kivételt a környezet detektálta (és terminálta a programot) a mi kivételkezelésünk helyett.

*Megjegyzés:* A *Valgrind* ás az *AFL* fuzzer résznél látható képek már a módosított forráskódú komponens tesztelése köszben készültek.

### Kommunikáció

A Parser komponens és az  általános feladatokat ellátó Backend komponens mind Docker konténerben fut, ahol egy közös hálózaton kommunikálnak (`bkw-network`). A külvilág felé csak a Backend publikál portot.
A Parser és a Backend komponens közti kommunikáció megvalósításához a gRPC framework-öt használtunk Protobuf sorosítással, amivel így gyors és megbízható kommunikáció.




