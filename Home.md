# Dokumentáció

## Technológia fókusz

###  Statikus analízis

**Sonarqube** első analízis eredményei [itt ](https://sonarcloud.io/summary/overall?id=bmetestandrest_test) találhatóak:
![kép](https://user-images.githubusercontent.com/65022765/237048487-19824bf7-b2de-459a-b857-c0e174d576b3.png)

A sonarcloud implementálását nem lokális formában, hanem githubon keresztül végeztem el. A hozzá tartozó commit és [issue ](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/issues/11)megtalálható a closed issuesban.

[Itt ](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/issues/13)van az Issue a hibák javításához.

A hibák javítása után eltűntek a bugok:

![kép](https://github.com/BME-MIT-IET/iet-hf-2023-test-and-rest/assets/65022765/6b4bab8c-69e7-41e3-aebc-89f8f8afa3de)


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


