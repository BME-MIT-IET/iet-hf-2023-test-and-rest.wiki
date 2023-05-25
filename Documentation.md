# Dokumentáció

## Technológia fókusz

###  Statikus analízis

**Sonarqube** első analízis eredményei [itt ](https://sonarcloud.io/summary/overall?id=bmetestandrest_test) találhatóak:
![kép](https://user-images.githubusercontent.com/65022765/237048487-19824bf7-b2de-459a-b857-c0e174d576b3.png)

A sonarcloud implementálását nem lokális formában, hanem githubon keresztül végeztem el. A hozzá tartozó commit és [issue ](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/issues/11)megtalálható a closed issuesban.

[Itt ](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/issues/13)van az Issue a hibák javításához.

A hibák javítása után eltűntek a bugok:
![kép](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/assets/65022765/bb4e4d86-813b-42ee-b271-f344e0ed8ee4)


Manuális github átvizsgáláshoz a [Game.java](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/main/src/components/utils/Game.java) file-t választottam. 

Megjegyzéseim/hibák:
* Csillag import
* [Lehetnének ](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#LL62C5-L66C6)egy sorban inicializálva a definícióval.
* [Lehetne ](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#LL83C9-L83C9)egy külön metódus, mondjuk populateScientists
* [Ezeket ](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L92)a 4-es sorokat ha logikailag egybe tartoznak külön metódusba szedném
* [Getter](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L112),setterek bárhol legyenek de ne középen, legyenek elöl vagy lent
* Null check sehol nincsen semmire, null check mindenhova.
* Van [kettő ](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L177)find egymás alatt, az egyik null-t a másik pedig new Objectet ad vissza ha nem talál elemet, a nevükben fel kéne tüntetni.
* Túl nagy, [szét kell szedni](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L202).
* [Rossz ](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L207)és [rosszabb ](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L216)castolások.
* Egész [switch ](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L219)lehetne egy method.
* [Nem mond semmit a függvény neve.](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L261)
* [Szintén nem mond semmit a függvény neve.](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L276)
* [Sortörés, formázás.](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L292)
* [Túl nagy metódus](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L319)
* [InstanceOf használata ??? (ez nem volt tiltott a hfben? xD)](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L370)
* [Castolás bármilyen check nélkül, mi van ha exceptiont dob?](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L403)
* [Castolás bármilyen check nélkül](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L437)
* [assert használata](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L522)
* [Sortörés](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L751)
* [Sortörés](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/blob/97cd210feaff0cbd147e17cb04d80ad991039703/src/components/utils/Game.java#L906)


Az elemzés a teljesség igénye nélkül készült, több mint 1000soros kódot review-zni rengeteg munka lenne jól.

## Termék/felhasználó fókusz

### Manuális tesztek

Manuális teszt tervek:
* Játék indítása
* Felhasználó hozzáadása
* Tapogatás
* Lépés


| ID | Test Case | Testing Steps | Expected Result | Status | Actual Result | Comments |
|--- | --- | --- | --- | --- | --- | --- |
| 1 | Játék indítása| Játék futtatása, start game megnyomása | Átlépünk a setup players mezőre | Passed | ![kép](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/assets/65022765/1efeac8f-066b-4f99-9651-86e761931e0b) | N/A |
| 2 | Craftolás megfelelő mennyiséggel | 1. Craft gomb lenyomása 2. Kiválasztás hogy mit készítsünk el.| Látjuk az elkészült varázslatott. | Passed | Elkészült varázslat: ![image](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/assets/100281589/024750b6-6c6c-4060-bd1c-e5fbd95b4151)
| 3 | Varázslat felhasználása magadra | 1. Crafted fülön varázslat megnyomása 2. Kiválasztás, hogy saját magunkra kenjük | Látjuk az Active fülön a magunkra kent varázslatott | Passed | Magunkra kent varázslat: ![image](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/assets/100281589/e0afff85-c3bf-41f1-88cb-82fc5f8d5c03)
| 4 | Játék megnyerése | 1. Move, míg lila mezőre nem érünk 2. Lila mezőn Touch 3.Majd a recept megtanulása 4. Folytatás előrről, míg az összes Lila mezőn nem jártunk | Winner felíratt látható a megfelelő játékosnál | Passed | Winner felirat: ![image](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/assets/100281589/53efe6bf-fb51-4577-ab9f-b6d44f903858)
| 5 | Játékosok hozzáadása | A setup players oldalon 'add' gombra nyomva név megváltoztatása nélkül.  | Nem történik semmi | Passed | 
![kép](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/assets/65022765/98bd5981-7b5a-4a3b-8952-b1b70bf99d68)
 |  |
| 6 | Játékosok hozzáadása | A setup players oldalon 'add' gombra nyomva név megváltoztatásával. | Megjelenik a név a játékosok között | Passed | 
![kép](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/assets/65022765/b5175d54-0cc7-4629-a251-ebb41154a47a)
 |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |



#### **Tesztek**:
**Id**: 1

**Test case**:**Játék indítása**

**Testing steps**:
* Program futtatása
* Exit megnyomása
* Start game megnyomása

**Status**: passed

**Actual result**:

A program futtatásakor egy ablak jelenik meg "BRAINDEAD" felirattal, és 2 gombbal amelyeken a "Start Game" és "Exit" jelenik meg.
 * Exit megnyomása esetén a program kilép.
 * Start game megnyomása esetén át leszünk irányítva a SetupPlayers page-re.

**Comment**: ---

**Felhasználó hozzáadása**

Mikor elérkezünk a SetupPlayers page-re ott az input field jelenik meg amely "[name]" feliratot tartalmazza, mellette pedig egy add gomb található.
Mikor rányomunk változtatás nélkül az Add gombra nem történik hozzáadás, viszont mikor változtatjuk a bemenetet és addoljuk a játékost akkor megjelenik az input mező alatt a hozzáadott játékos.
![kép](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/assets/65022765/db8a2bca-a616-49fe-87f6-92273e5d3405)

A start game megnyomására nem történik reakció egészen addig ameddig legalább két játékos hozzá nem lett adva a játékosokhoz.

A startgame-re nyomva megjelenik a játéktábla:
![kép](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/assets/65022765/87e51d39-0bb1-4122-a977-d67b787118fd)

**Tapogatás**

Tapogatásra a felhasználó felületen a touch gomb megnyomásával van lehetőség.

* Amennyiben nem található semmi a mezőn egy üzenet jelenik meg:
![kép](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/assets/65022765/83a9f1ae-3a6c-4588-848b-025afbb9673d)
* Amennyiben sikeresen felvettünk valamit külön ablakban megjelenik az item és a move gomb inaktívvá vállik:
![image](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/assets/100281589/80cf063d-eafe-454d-99d6-f605a02f37f0)


**Lépés**

Lépés a felhasználói felületen a move gomb megnyomásával tehető meg.
A lépés mindössze egy random szomszédos mezőre helyezi a játékost és inaktívvá teszi a gombot, hiszen körönként csak egyszer léphetünk.



