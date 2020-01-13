# Felhasználói dokumentáció + használati útmutató
## Általános megoldások a program, programrészek személyre szabásához
A személyre szabás elősegítéséhez igyekeztünk úgy megépíteni az okostükröt, hogy a Raspberry USB portjai mindig elérhetőek legyenek. Így van lehetőségünk egeret, illetve billentyűzetet csatlakoztatni a tükörhöz. Ezután grafikusan vagy akár terminálból is tudunk végrehajtani módosításokat. A program mappája a következő helyen érhető el: `/home/pi/Documents/Projekt`. Amennyiben a program újraindítása szükséges, kérjük gépelje be a következő sort a terminálba: `sudo python /home/pi/Documents/Projekt/mainv2.py`.  
## Az okostükör beüzemelése összeszerelt, szoftveresen feltelepített esetben
Az általunk készített okostükör használatba vétele összeszerelt állapotban rendkívül egyszerű. Ebben az esetben elegendő az áramforráshoz csatlakoztatni, és amint bejön a képernyő (igaz észrevétlenül) de már működik is. A pontos működéshez internetkapcsolat szükséges, mely megoldható vezetékes és vezeték nélküli módon is.  
Amennyiben gond nélkül működik a rendszer körülbelül a mozgás érzékelése után tíz másodperccel már indul is a MagicMirror program.
### MagicMirror program testreszabása
A testreszabáshoz nincs más teendőnk, mint tájékozódni a következő oldalon: [MagicMirror moduljai](https://github.com/MichMich/MagicMirror/tree/master/modules/default). Amelyik modult szeretnénk használni, annak a config részét a `/home/pi/Documents/Projekt/MagicMirror` mappában található `config.js`-be kell másolni és már működik is. Amennyiben az egyes modulokat is szeretné külön testreszabni, kérjük tájékozódjon a fenti oldalakon. 
### Twitter posztolás
A Twitter posztolás teljeskörű használathoz szükséges rendelkezni fejlesztői (developer) Twitter fiókkal. Ez amiatt szükséges, hogy a segédprogramban, ahol meg kell adni a különböző egyedi kulcsokat és tokeneket, azok rendelkezésre álljanak. Ezeket a kulcsokat és tokeneket a keys.py fájlba kell bemásolni és egyéb teendőnk nincs is a Twitter használatával.  
Amennyiben szeretnénk bővíteni vagy éppen átalakítani az előre beírt Twitter üzeneteket ezt megtehetjük, ha módosítjuk a _main_ programban a `messages` tömb értékeit.
Amennyiben ezzel végeztünk nincs más dolgunk, mint az okostükrön található gombot megnyomni amikor szeretnénk és el fog indulni a posztolás előtti visszaszámlálás. A LED kék színű felvillanása jelzi, hogy a gombnyomás érzékelve lett. Ezt követően hét másodpercig zölden fog villogni a LED, majd az utolsó három másodpercben pirosan. A fotó a háttérben fog készülni. Amennyiben a fotó sikeresen feltöltődik a Twitterre, azt a LED világoskék felvillanása jelzi.
## Amennyiben feltelepített szoftverrel, de nem összeszerelve kapja meg a tükröt
Ekkor a fentieken kívül egyetlen dolga van, fizikálisan összeszerelni az okostükröt. Ehhez segítségképpen elkészítettünk egy kapcsolási rajzot, mely a következő linken érhető el: [SmartMirror Pi kapcsolási rajza](https://twitter.com/JoosTibor/status/1216643759544455169/photo/1).  
Ezután amennyiben mindent helyesen összekötött már használható is az okostükör. A módosításokat a fentebb említett móddal megegyezően lehet végezni.
## Amennyiben meg szeretné építeni az okostükröt mi a teendője?
Az okostükör fejlesztését ajánljuk mindenkinek, aki egy kicsit is szeretne elmélyülni a mikroelektromechanika világában. Különösebb előképzettséget nem feltételez, de előnyt jelent a Python és a Shell programozási nyelvek ismerete.  
A megépítéshez szükséges hardveres elemek:
* [Raspberry Pi](https://www.aliexpress.com/item/32901704998.html?spm=a2g0s.9042311.0.0.1d044c4dpAbbPD)
* [Raspberry Pi Camera](https://www.aliexpress.com/item/32726563700.html?spm=a2g0s.9042311.0.0.1d044c4dpAbbPD)
* [PIR mozgásérzékelő Raspberry Pi-hez](https://www.rpibolt.hu/termek/pir_mozgaserzekelo_szenzor_raspberry_pi-hez_ajandek_kabellel.html)
* [LED és Button szenzorok](https://www.aliexpress.com/item/32791052041.html?spm=a2g0s.9042311.0.0.add84c4dMKnBad)
* HDMI-s monitor
* Fényáteresztő fényes fólia/reflexsziós üveg
* Faanyag  


Amennyiben a hardveres elemek rendelkezésre állnak nincs más dolga, mint leklónoznia a Raspberry Pi-re a következő két github mappát: [SmartMirror Pi Github](https://github.com/joostibor/smartmirror_pi/), [MagicMirror Github](https://github.com/MichMich/MagicMirror).  
Bármilyen hiba felmerülése esetén ajánljuk figyelmébe a fejlesztői dokumentációt.  

Az okostükör elkészítéséhez mindenkinek sok sikert, használatához sok örömöt kívánunk!