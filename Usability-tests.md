# Usability tests

## Letöltés, telepítés, futtatás

### Letöltés
#### Tapasztalat:
A szoftver forráskódja elérhető githubon, publikus repositoryban. A letöltéshez szükséges egy git kliens, mellyel nem feltétlen rendelkezik minden felhasználó. Ezen kívül a teljes forráskód elérhető zip formátumban, mely egyszerűbben letölthető.

### Telepítés
#### Tapasztalat
A játékot nem szükséges telepíteni.
Ezzel szemben, mivel csak a forráskód elérhető, minden felhasználó magéénak kell fordítsa. Ehhez feltétlen szükséges, hogy a java jdk és a maven telepítve legyen. Ez okozhat némi kellemetlenséget.

#### Javaslatok
Az egyszerű indítás miatt javasoljuk, hogy egy jar file-t tegyenek közzé a legfrissebb stabil verzióval, ezzel elkerülve a fordítás nehézségeit. A forrásfájlok láttán az egyszerű felhasználó megijedhet, és fennáll a veszélye, hogy inkább a konkurencia termékét választja.

## Szoftver

### Főmenü
#### Tapasztalat
Az ablak fix méretű, nem állítható, és ráadásul az is zavaró, hogy nem fullscreenben van. A fix méret pixelben van megadva, tehát egy nagy (>=4k) felbontású kijelzőn nem is olvashatók a szövegek. A menü kezelése egyértelmű, a felhasználó nem zavarodik meg a túl sok funkció láttán. A design minimális. 

#### Javaslat
Az ablak mérete legyen állítható, és a vezérlők és a szöveg mérete skálázódjon az ablak nagyításával.

### Játék beállításai
#### Tapasztalat
Az ablak a főmenühöz hasonlóan nem állítható méretű. A szoftver kevés visszajelzést ad. Nem egyértelmű, hogy hány játékost lehet felvenni. 0 felvett játékos esetén csak egyszerűen nem indul a játék, de nem ad hibajelzést. Két azonos játékosnév esetén nem engedi második alkalommal ugyanazt felvenni, de nincs visszajelzés. Üres felhasználónévvel hasonló a helyzet. Miután a felhasználó felvett egy játékost, annak neve benne marad a szövegdobozban. A felvett játékosokat utólag nem lehet törölni, esetleges elírás vagy névváltozás esetén a szoftvert újra kell indítani.

#### Javaslatok
- A szoftver adjon visszajelzést hibaüzenetek, felugró ablakok formájában.
- Legyen megjelölve a minimum és maximum játékosszám.
- Felvétel után törlődjön a játékos neve az inputból.
- Lehessen játékost törölni.

### Játékpálya

#### Tapasztalat
- Nem egyértelmű a mezők színkódolása.
- A mezőhatárok inkább útvonalaknak látszanak.
- A mezőhatárok nem egyértelműek.

#### Javaslatok
- A mezők típusa legyen egyértelműbb. Például kis rajzokkal, mintákkal.

### Kezelőfelület

#### Tapasztalat

- Megzavarja a felhasználókat.
- A karakter/aktuális játékos megjelenítése félrevezető.
- A karakter inventory-ja megtévesztő. Nem egyértelmű, hogy az aktuális mező tartalmát látjuk rajta vagy tényleg a karakter felvett tárgyait.
- Aránytalan a gombok mérete: az action gombok túlzott méretűek, a szövegek nagyon kicsik. Az inventory fülei is nehezen kattinthatóak a kicsi méret miatt.
- Az "aminoacid" színe megegyezik az egyik mezőtípus színével. Ez arra ad gyanút, hogy ezen a mezőn lehet aminoacidot felvenni. De akkor hol lehet nukleotidot?

#### Javaslatok

- Jobban legyenek csoportosítva a kezelőszervek. Különüljenek el egyértelműbben az egységek.

## Akciók

- Nem derül ki egyértelműen, hogy hányszor lehet az egyes lépéseket elvégezni. Nem minden gomb sötétedik el használat után. (A dialógus ablak csak az "ok" gombra tiltja le az akció gombját a kör hátralévő részére, bezárás hatására nem.)

### Move
- 

- 

### Touch
- Nem egyértelmű, hogy lehet-e passzolni (csak a dialógus bezárásával).
- A genetikai kódok felvétel után nem jelennek meg sehol.

- Inkább csak egy igen/nem opció legyen a dialógusban.

#### Craft
- Nem derül ki, hogy ki, hogy egy felvett genetikai kód lekraftolásához mennyi nyersanyag szükséges.

- Craftolás előtt jelenjen meg, hogy mennyi nyersanyag szükséges.

#### Rob
- 

- 






