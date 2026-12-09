# ServiBe – Teljes rendszer- és funkcionális specifikáció

## 1. Projektadatok

**Projekt neve:** ServiBe  
**Intézmény:** Bajai SZC Türr István Technikum  
**Osztály:** 13.A  
**Képzés:** Szoftverfejlesztő  
**Készítők:**
- Hujber Enzó Meliton
- Horváth Dániel Gábor

**Célterület:** Magyarország

**Technológiai alapok:**
- Frontend: Angular, TypeScript, HTML, SCSS, Bootstrap
- Backend: Node.js, Express.js
- Adatbázis: MySQL
- Verziókezelés: Git, GitHub



---

## 2. A projekt bemutatása

A ServiBe egy magyarországi szolgáltatókereső és szolgáltatáskezelő webalkalmazás. Célja, hogy egyetlen online felületen kapcsolja össze a szolgáltatásokat kereső ügyfeleket és a szolgáltatást nyújtó szakembereket.

A rendszer lehetőséget biztosít arra, hogy az ügyfelek különböző kategóriákban keressenek szakembereket, megtekintsék azok bemutatkozását és szolgáltatásait, ajánlatot kérjenek, időpontot egyeztessenek, valamint kapcsolatot tartsanak a kiválasztott szolgáltatóval.

A szolgáltatók saját profilt hozhatnak létre, bemutathatják tevékenységüket, kezelhetik szolgáltatásaikat, válaszolhatnak az ügyfelek megkereséseire, és nyomon követhetik a hozzájuk érkező foglalásokat.

A rendszer egyik fő célja, hogy a szolgáltatáskeresés, az ajánlatkérés és az időpont-egyeztetés ne különböző felületeken, hanem egy egységes platformon történjen.

## 3. A projekt célja

A ServiBe célja egy könnyen használható, átlátható és megbízható online szolgáltatói platform létrehozása.

A rendszer az alábbi problémákra kínál megoldást:

- A megfelelő szakember megtalálása sokszor időigényes.
- A szolgáltatók elérhetőségei és szolgáltatásai különböző oldalakon találhatók meg.
- Az ajánlatkérés és az időpont-egyeztetés gyakran több külön kommunikációs csatornán történik.
- Az ügyfelek számára nehéz lehet összehasonlítani a különböző szolgáltatókat.
- A szolgáltatóknak nincs mindig egyetlen felületük a szolgáltatásaik és ügyfélmegkereséseik kezelésére.

A ServiBe ezeket a folyamatokat egy közös rendszerben fogja össze.

## 4. Célközönség

A ServiBe elsődleges célközönségét azok a Magyarországon élő magánszemélyek, egyéni vállalkozók és vállalkozások alkotják, akik szolgáltatásokat szeretnének keresni, kínálni vagy igénybe venni.

A platform célja, hogy mindkét oldal számára egyszerűbbé tegye a szolgáltatásokkal kapcsolatos ügyintézést.

### 4.1. Szolgáltatást kereső magánszemélyek

Olyan felhasználók, akik különböző hétköznapi vagy speciális feladatok elvégzéséhez szakembert keresnek.

Jellemző igényeik:
- Megbízható szakemberek gyors megtalálása.
- Szolgáltatások és árak összehasonlítása.
- Szolgáltatói profilok és értékelések megtekintése.
- Ajánlatok bekérése és összehasonlítása.
- Időpontok egyeztetése és foglalása.
- Egyszerű kapcsolattartás a kiválasztott szolgáltatókkal.

### 4.2. Egyéni vállalkozók és önálló szakemberek

Olyan szakemberek, akik saját szolgáltatásaikat szeretnék bemutatni, és új ügyfeleket szeretnének elérni.

Jellemző igényeik:
- Online megjelenési lehetőség biztosítása.
- Saját szolgáltatások bemutatása.
- Új ügyfelek elérése.
- Ajánlatkérések fogadása és kezelése.
- Foglalások és ügyfélmegkeresések áttekintése.
- Szakmai hírnév építése az ügyfélértékelések segítségével.

### 4.3. Kis- és középvállalkozások

Olyan vállalkozások, amelyek különböző szolgáltatásokat kínálnak, és szeretnék bővíteni ügyfélkörüket, valamint erősíteni online jelenlétüket.

Jellemző igényeik:
- Vállalkozásuk online bemutatása.
- Több szolgáltatás együttes megjelenítése.
- Új érdeklődők és ügyfelek elérése.
- Ügyfélmegkeresések kezelése.
- Szolgáltatásaik és ajánlataik naprakészen tartása.
- Online jelenlétük és ismertségük növelése.

### 4.4. Helyi szolgáltatásokat kereső ügyfelek

Olyan felhasználók, akik elsősorban a lakóhelyükön vagy annak közelében szeretnének szolgáltatást igénybe venni.

Jellemző igényeik:
- A közelben elérhető szakemberek megtalálása.
- A szolgáltatók földrajzi elhelyezkedésének megismerése.
- A szolgáltatási területek összehasonlítása.
- Helyi szolgáltatók elérhetőségének megtekintése.
- A megfelelő szolgáltató kiválasztása.

## 5. Szolgáltatási kategóriák

A rendszerben a szolgáltatások kategóriákba rendezve jelennek meg. A kategóriák célja, hogy segítsék az ügyfeleket a megfelelő szakember megtalálásában.

Tervezett fő kategóriák:

| Kategória | Példák |
|---|---|
| Építőipar | Festés, burkolás, villanyszerelés, vízszerelés |
| Otthon és háztartás | Takarítás, kertgondozás, költöztetés |
| Járművek | Autószerelés, autókozmetika, gumiszerviz |
| Szépségápolás | Fodrászat, kozmetika, manikűr |
| Kreatív szolgáltatások | Fotózás, videózás, grafikai tervezés |
| Oktatás | Magánóra, nyelvoktatás, korrepetálás |
| Informatika | Webfejlesztés, számítógép-javítás, informatikai segítség |
| Állatok | Kisállat-felügyelet, kutyakozmetika, kutyasétáltatás |

A kategóriák a rendszerben kezelhető módon jelennek meg, így a kínálat rendszerezhető és bővíthető.

---

## 6. Felhasználói szerepkörök és jogosultságok

A rendszer három fő jogosultsági szintet különböztet meg:

**Vendég**
- Nyilvános tartalmak megtekintése.
- Szolgáltatók és szolgáltatások böngészése.
- Regisztráció és bejelentkezés.

**Bejelentkezett felhasználó**
- Saját profil kezelése.
- Kedvencek kezelése.
- Ajánlatkérések kezelése.
- Üzenetküldés.
- Foglalások kezelése.
- Értékelések írása a rendszer szabályai szerint.

A bejelentkezett felhasználó szolgáltatói jogosultságot is használhat, ha szolgáltatóként kíván megjelenni a platformon.

**Adminisztrátor**
- Adminisztrációs funkciók használata.
- Felhasználók és szolgáltatói tartalmak felügyelete.
- Kategóriák kezelése.
- Bejelentések és moderációs feladatok kezelése.

A felhasználók kizárólag a saját jogosultsági szintjüknek megfelelő műveleteket végezhetik el.

---

## 7. A rendszer fő funkciói

### 7.1. Főoldal

A főoldal a rendszer központi felülete.

Feladata:
- A ServiBe bemutatása.
- A fő szolgáltatási kategóriák megjelenítése.
- A szolgáltatók és szolgáltatások felfedezésének támogatása.
- A keresési lehetőség biztosítása.
- A regisztráció és bejelentkezés elérhetővé tétele.

A főoldalnak áttekinthető módon kell bemutatnia a platform legfontosabb funkcióit.

### 7.2. Regisztráció és bejelentkezés

A rendszer lehetőséget biztosít új felhasználói fiók létrehozására és a meglévő fiókba történő bejelentkezésre.

A regisztráció során a felhasználónak meg kell adnia a fiók létrehozásához szükséges adatokat.

A rendszer feladata:
- A kötelező adatok ellenőrzése.
- Az e-mail-cím egyediségének ellenőrzése.
- A jelszó biztonságos tárolása.
- A hibás vagy hiányos adatok jelzése.
- A bejelentkezési adatok ellenőrzése.
- A jogosultságok kezelése.

A felhasználó a saját fiókjához kapcsolódó adatokat kezelheti.

### 7.3. Felhasználói profil

Minden regisztrált felhasználó rendelkezik saját profillal.

A profil a felhasználóhoz kapcsolódó alapvető információkat tartalmazza.

A felhasználó lehetőséget kap:
- Saját adatainak megtekintésére.
- Adatainak módosítására.
- Profilinformációinak kezelésére.
- Saját tevékenységeihez kapcsolódó információk megtekintésére.

A személyes adatok kizárólag az arra jogosult személyek számára érhetők el.

### 7.4. Szolgáltatói profil

A szolgáltatók külön profillal jelenhetnek meg a platformon.

A profil célja, hogy az ügyfelek megismerhessék a szolgáltatót és annak tevékenységét.

A szolgáltatói profil tartalmazhat:
- Szolgáltató nevét vagy vállalkozásának nevét.
- Bemutatkozást.
- Profilképet.
- Elérhetőségi információkat.
- Működési területet.
- Kínált szolgáltatásokat.
- Értékeléseket.
- Ellenőrzési státuszra vonatkozó információkat.

A szolgáltató kezelheti saját profiljának adatait.

### 7.5. Szolgáltatáskezelés

A szolgáltatók lehetőséget kapnak saját szolgáltatásaik létrehozására és kezelésére.

Egy szolgáltatás bemutatásához szükséges lehet:
- A szolgáltatás megnevezése.
- Részletes leírása.
- Kategóriája.
- Ára vagy árazási módja.
- A szolgáltatás helye vagy működési területe.
- Kapcsolódó képek.

A szolgáltató módosíthatja és kezelheti saját szolgáltatásainak adatait.

Az ügyfelek megtekinthetik az elérhető szolgáltatásokat és azok részleteit.

### 7.6. Keresési és szűrési rendszer

A keresőrendszer feladata, hogy az ügyfelek gyorsan megtalálják a számukra megfelelő szolgáltatót.

A keresés során a felhasználók a következő szempontokat használhatják:
- Szolgáltatás neve.
- Szolgáltatási kategória.
- Település vagy földrajzi terület.
- Szolgáltató neve.
- Ár vagy árkategória.
- Értékelés.

A találatok áttekinthető formában jelennek meg.

A keresési és szűrési feltételek kombinálhatók, hogy a felhasználó pontosabb találatokat kapjon.

### 7.7. Kedvencek

A bejelentkezett felhasználók kedvencként menthetik a számukra érdekes szolgáltatókat.

A funkció célja, hogy a felhasználók később könnyen visszataláljanak a kiválasztott szolgáltatókhoz.

A felhasználó:
- Kedvencekhez adhat szolgáltatókat.
- Eltávolíthat szolgáltatókat a kedvencek közül.
- Megtekintheti saját kedvenceinek listáját.

A kedvencek listája felhasználónként különül el.

### 7.8. Ajánlatkérés

Az ügyfelek ajánlatot kérhetnek a szolgáltatóktól.

Az ajánlatkérés célja, hogy az ügyfél részletesen leírhassa az igényét, a szolgáltató pedig ez alapján árajánlatot vagy szolgáltatási javaslatot készíthessen.

Az ajánlatkéréshez kapcsolódhat:
- A keresett szolgáltatás.
- Az igény részletes leírása.
- A szolgáltatás helyszíne.
- Az ügyfél által megadott időpont vagy időszak.
- Egyéb, a szolgáltatás teljesítéséhez szükséges információ.

Az ügyfél megtekintheti a saját ajánlatkéréseit és azok állapotát.

### 7.9. Ajánlatadás

A szolgáltató megtekintheti a hozzá érkező ajánlatkéréseket, és válaszolhat azokra.

Az ajánlat tartalmazhat:
- Az ajánlott szolgáltatás leírását.
- Az árat vagy díjazást.
- A teljesítés feltételeit.
- A vállalt időpontot vagy időszakot.
- Egyéb fontos információkat.

Az ügyfél megtekintheti a kapott ajánlatokat, és dönthet azok elfogadásáról vagy elutasításáról.

Az ajánlatok állapotának egyértelműen követhetőnek kell lennie mindkét fél számára.

### 7.10. Időpontfoglalás

A rendszer lehetőséget biztosít arra, hogy az ügyfél időpontot egyeztessen vagy foglaljon a szolgáltatónál.

A foglalás a szolgáltatáshoz és az érintett felhasználókhoz kapcsolódik.

A foglalás során kezelni kell:
- A kiválasztott szolgáltatást.
- Az ügyfelet.
- A szolgáltatót.
- A foglalás időpontját.
- A foglalás állapotát.
- A kapcsolódó megjegyzéseket.

Az ügyfél és a szolgáltató is megtekintheti a hozzá kapcsolódó foglalásokat.

### 7.11. Üzenetküldés

A rendszer lehetőséget biztosít az ügyfelek és szolgáltatók közötti kommunikációra.

Az üzenetküldés célja, hogy a felek a szolgáltatással, ajánlatkéréssel vagy foglalással kapcsolatos kérdéseiket egy helyen intézhessék.

A rendszernek biztosítania kell:
- Üzenetek küldését.
- Beérkezett üzenetek megtekintését.
- Beszélgetések elkülönítését.
- Az üzenetek időrendi megjelenítését.

A felhasználók csak azokhoz a beszélgetésekhez férhetnek hozzá, amelyekben részt vesznek, vagy amelyek megtekintésére jogosultságuk van.

### 7.12. Értékelési rendszer

A rendszer lehetőséget biztosít arra, hogy az ügyfelek értékeljék az igénybe vett szolgáltatásokat.

Az értékelés célja, hogy segítsen a későbbi ügyfeleknek a megfelelő szolgáltató kiválasztásában.

Az értékelés tartalmazhat:
- Pontszámot.
- Szöveges véleményt.
- Az értékelés időpontját.

Az értékelések a megfelelő szolgáltatóhoz kapcsolódnak.

Az értékelési rendszernek meg kell akadályoznia a jogosulatlan vagy nem valós értékeléseket.

### 7.13. Értesítések

A rendszer értesítésekkel tájékoztatja a felhasználókat a számukra fontos eseményekről.

Értesítést válthat ki például:
- Új ajánlatkérés érkezése.
- Ajánlat érkezése.
- Ajánlat elfogadása vagy elutasítása.
- Foglalás létrejötte vagy állapotváltozása.
- Új üzenet érkezése.
- Értékelés érkezése.

Az értesítések célja, hogy a felhasználók időben értesüljenek a fiókjukat érintő változásokról.

### 7.14. Szolgáltatói ellenőrzés

A platform célja, hogy megbízható szolgáltatói kínálatot biztosítson.

Ennek érdekében a szolgáltatói profilok ellenőrzésére lehetőség van.

Az ellenőrzés célja:
- A szolgáltató által megadott információk felülvizsgálata.
- A szükséges dokumentumok vagy igazolások ellenőrzése.
- A szolgáltatói státusz kezelése.
- Az ellenőrzés eredményének nyilvántartása.

A rendszerben egyértelműen meg kell különböztetni az ellenőrzött és az ellenőrzés alatt álló szolgáltatókat.

### 7.15. Adminisztrációs felület

Az adminisztrációs felület a rendszer felügyeletét támogatja.

Az adminisztrátor feladatai:
- Felhasználói fiókok kezelése.
- Szolgáltatói profilok ellenőrzése.
- Kategóriák kezelése.
- Bejelentett tartalmak vizsgálata.
- Nem megfelelő vagy szabályellenes tartalmak kezelése.
- A platform működésének felügyelete.

Az adminisztrációs funkciók kizárólag megfelelő jogosultsággal érhetők el.

---

## 8. Felhasználói munkafolyamatok

### 8.1. Ügyfél munkafolyamata

1. A látogató megnyitja a ServiBe weboldalát.
2. Megkeresi a számára szükséges szolgáltatást.
3. Kiválasztja a megfelelő kategóriát vagy keresési feltételeket használ.
4. Megtekinti a szolgáltatók profilját.
5. Kiválasztja a számára megfelelő szolgáltatót.
6. Bejelentkezik vagy regisztrál.
7. Ajánlatot kér, vagy a rendelkezésre álló lehetőségek alapján időpontot egyeztet.
8. Megtekinti a kapott ajánlatot.
9. Elfogadja vagy elutasítja az ajánlatot.
10. Kezeli a kapcsolódó foglalást.
11. A szolgáltatás igénybevétele után értékelheti a szolgáltatót.

### 8.2. Szolgáltatói munkafolyamat

1. A szolgáltató regisztrál a platformon.
2. Létrehozza vagy kiegészíti szolgáltatói profilját.
3. Megadja a kínált szolgáltatásokat.
4. Kezeli a profilját és szolgáltatásait.
5. Fogadja az ügyfelek ajánlatkéréseit.
6. Elkészíti és elküldi az ajánlatokat.
7. Kezeli a foglalásokat.
8. Kommunikál az ügyfelekkel.
9. Megtekinti az ügyfelek értékeléseit.

### 8.3. Adminisztrátori munkafolyamat

1. Az adminisztrátor belép a megfelelő jogosultsággal.
2. Megtekinti a rendszerben kezelt felhasználókat és tartalmakat.
3. Ellenőrzi a szolgáltatói profilokat.
4. Kezeli a bejelentéseket.
5. Szükség esetén intézkedik a nem megfelelő tartalmakkal kapcsolatban.
6. Kezeli a szolgáltatási kategóriákat.

---

## 9. Üzleti és működési szabályok

A rendszer működésének egyértelműnek és következetesnek kell lennie.

### 9.1. Felhasználói szabályok
- Minden felhasználói fiókhoz egyedi azonosítás szükséges.
- A felhasználók csak a saját adataikat és a számukra engedélyezett információkat kezelhetik.
- A szolgáltatói funkciók csak megfelelő szolgáltatói jogosultsággal használhatók.
- Az adminisztrációs funkciók kizárólag adminisztrátori jogosultsággal érhetők el.

### 9.2. Ajánlatkérési szabályok
- Az ajánlatkérésnek egyértelműen kapcsolódnia kell az ügyfélhez és a kiválasztott szolgáltatóhoz.
- Az ajánlatkérések állapotának követhetőnek kell lennie.
- Az ügyfél és a szolgáltató csak a jogosultságának megfelelő műveleteket végezheti el.

### 9.3. Foglalási szabályok
- A foglalásnak kapcsolódnia kell az ügyfélhez és a szolgáltatóhoz.
- A foglalás állapotát mindkét érintett fél számára követhetővé kell tenni.
- A foglalás módosítására és lemondására vonatkozó feltételeket a rendszernek egyértelműen meg kell jelenítenie.

### 9.4. Értékelési szabályok
- Értékelést csak jogosult felhasználó adhat.
- Az értékelésnek a megfelelő szolgáltatáshoz vagy szolgáltatóhoz kell kapcsolódnia.
- Az értékelések moderálhatók.

---

## 10. Adatbázis-követelmények

Az adatbázis feladata a rendszer működéséhez szükséges adatok biztonságos és következetes tárolása.

Az adatbázisnak biztosítania kell az adatok közötti kapcsolatok kezelését, az adatok épségének megőrzését és a jogosultságok szerinti hozzáférést.

### 10.1. Tárolandó fő adatkörök

| Adatkör | Feladata |
|---|---|
| Felhasználók | Regisztrált felhasználók adatai |
| Jogosultságok | A felhasználók szerepkörei és hozzáférései |
| Szolgáltatói profilok | A szolgáltatók bemutatkozó adatai |
| Kategóriák | A szolgáltatások csoportosítása |
| Szolgáltatások | A szolgáltatók által kínált szolgáltatások |
| Kedvencek | A felhasználók által mentett szolgáltatók |
| Ajánlatkérések | Az ügyfelek megkeresései |
| Ajánlatok | A szolgáltatók válaszai |
| Foglalások | A szolgáltatásokhoz kapcsolódó időpontok |
| Üzenetek | A felhasználók közötti kommunikáció |
| Értékelések | A szolgáltatásokról és szolgáltatókról adott vélemények |
| Értesítések | A felhasználókat érintő rendszerüzenetek |
| Ellenőrzések | A szolgáltatók ellenőrzési folyamatai |
| Bejelentések | A felhasználók által jelzett problémák |

### 10.2. Adatkapcsolatok

Az adatbázisban biztosítani kell az alábbi logikai kapcsolatokat:

- Egy felhasználóhoz egy saját felhasználói profil tartozik.
- Egy szolgáltatói profil egy felhasználóhoz kapcsolódik.
- Egy szolgáltató több szolgáltatást is kezelhet.
- Egy kategóriához több szolgáltatás tartozhat.
- Egy felhasználó több szolgáltatót is elmenthet kedvencként.
- Egy ügyfél több ajánlatkérést küldhet.
- Egy ajánlatkéréshez ajánlat vagy ajánlatok kapcsolódhatnak.
- Egy foglalás egy ügyfélhez és egy szolgáltatóhoz kapcsolódik.
- Egy beszélgetésben több üzenet szerepelhet.
- Egy szolgáltatóhoz több értékelés kapcsolódhat.
- Egy felhasználóhoz több értesítés tartozhat.
- Egy szolgáltatói profilhoz ellenőrzési információk kapcsolódhatnak.

### 10.3. Adatkezelési követelmények

- Az adatok között biztosítani kell a megfelelő kapcsolatokat.
- A kötelező adatok nem maradhatnak üresen.
- Az egyedi azonosítóknak biztosítaniuk kell a rekordok megkülönböztetését.
- A kapcsolódó adatok épségét meg kell őrizni.
- A törlési és módosítási műveletek során figyelembe kell venni az adatkapcsolatokat.
- A személyes adatokat csak a szükséges mértékben szabad kezelni.
- A jelszavak nem tárolhatók olvasható formában.

---

## 11. Biztonsági és adatvédelmi követelmények

A rendszernek védenie kell a felhasználók személyes adatait és a platformon tárolt információkat.

Alapvető követelmények:
- Biztonságos felhasználói azonosítás.
- Jogosultságok ellenőrzése minden védett műveletnél.
- Jelszavak biztonságos tárolása.
- Hibás vagy jogosulatlan hozzáférési kísérletek kezelése.
- Bemeneti adatok ellenőrzése.
- Az adatbázis védelme a jogosulatlan hozzáféréstől.
- A felhasználói adatokhoz való hozzáférés korlátozása.
- A személyes adatok kezelése az adatvédelmi előírásoknak megfelelően.

A rendszer kialakításakor figyelembe kell venni a GDPR előírásait.

A felhasználók számára egyértelmű tájékoztatást kell biztosítani az adatkezelésről.

---

## 12. Felhasználói felület és használhatóság

A ServiBe felületének modernnek, áttekinthetőnek és könnyen kezelhetőnek kell lennie.

### 12.1. Megjelenés
- Egységes arculat és vizuális megjelenés.
- Könnyen áttekinthető elrendezés.
- Jól elkülönülő funkciók.
- Olvasható szövegek és megfelelő kontraszt.
- Egységes gombok, űrlapok és navigációs elemek.

### 12.2. Reszponzivitás

A webalkalmazásnak különböző képernyőméreteken is használhatónak kell lennie.

A felületnek támogatnia kell:
- Asztali számítógépeket.
- Laptopokat.
- Táblagépeket.
- Mobiltelefonokat.

### 12.3. Felhasználói visszajelzések

A rendszernek egyértelmű visszajelzést kell adnia a felhasználói műveletekről.

Például:
- Sikeres regisztráció.
- Sikeres bejelentkezés.
- Sikeres adatmentés.
- Sikeres ajánlatküldés.
- Sikeres foglalás.
- Hibás vagy hiányzó adatok.
- Jogosultság hiánya.

---

## 13. Nem funkcionális követelmények

A rendszernek a funkcionális elvárások mellett az alábbi minőségi követelményeknek is meg kell felelnie.

**Megbízhatóság:** A rendszernek következetesen kell kezelnie a felhasználói műveleteket és az adatokat.

**Teljesítmény:** A gyakori műveleteknek és az oldalak betöltésének megfelelő sebességgel kell működniük.

**Biztonság:** A személyes és üzleti adatokhoz csak megfelelő jogosultsággal lehessen hozzáférni.

**Bővíthetőség:** A rendszer kialakításának lehetővé kell tennie új szolgáltatási kategóriák és funkciók későbbi hozzáadását.

**Karbantarthatóság:** A rendszernek áttekinthetően fejleszthetőnek és javíthatónak kell lennie.

**Használhatóság:** A funkcióknak egyértelműen és könnyen kezelhetően kell megjelenniük.

---

## 14. Üzleti modell

A ServiBe hosszú távú célja egy fenntartható, bevételt termelő szolgáltatói platform kialakítása.

A platform üzleti modelljének alapja a szolgáltatók és az ügyfelek összekapcsolása.

A bevételszerzés lehetséges irányai:
- Előfizetéses szolgáltatói csomagok.
- Kiemelt szolgáltatói megjelenés.
- Fizetett hirdetési lehetőségek.
- Későbbiekben a platformon keresztül létrejött szolgáltatások utáni jutalék.

A konkrét díjak, csomagok, fizetési feltételek és jutalékok nem képezik a jelen specifikáció végleges funkcionális követelményeit.

---

## 15. Tesztelési és elfogadási követelmények

A rendszer akkor tekinthető megfelelően működőképesnek, ha a meghatározott funkciók tesztelhetők és a hozzájuk tartozó elvárt eredményeket teljesítik.

A tesztelés során ellenőrizni kell:

### 15.1. Felhasználói fiókok
- Sikeres regisztráció.
- Bejelentkezés.
- Hibás adatok kezelése.
- Jogosultságok ellenőrzése.
- Saját profil módosítása.

### 15.2. Szolgáltatói funkciók
- Szolgáltatói profil létrehozása és kezelése.
- Szolgáltatások létrehozása és módosítása.
- Szolgáltatások megjelenítése.
- Szolgáltatói ellenőrzési folyamat kezelése.

### 15.3. Keresés
- Szolgáltatók keresése.
- Kategória szerinti szűrés.
- Helyszín szerinti szűrés.
- Több keresési feltétel együttes használata.

### 15.4. Ügyfélfolyamatok
- Kedvencek kezelése.
- Ajánlatkérés létrehozása.
- Ajánlat megtekintése.
- Ajánlat elfogadása vagy elutasítása.
- Foglalás kezelése.
- Üzenetküldés.
- Értékelés leadása.

### 15.5. Adminisztráció
- Felhasználók kezelése.
- Szolgáltatói profilok ellenőrzése.
- Bejelentések kezelése.
- Kategóriák kezelése.
- Jogosulatlan adminisztrációs hozzáférés megakadályozása.

### 15.6. Általános működés
- Reszponzív megjelenés.
- Adatbázis-kapcsolat működése.
- Hibás adatok kezelése.
- Jogosulatlan hozzáférések megakadályozása.
- Adatok következetes mentése és lekérdezése.

---

## 16. A projekt sikerességének feltételei

A projekt akkor tekinthető sikeresnek, ha:

- Az ügyfelek képesek szolgáltatókat keresni és kiválasztani.
- A szolgáltatók képesek profiljukat és szolgáltatásaikat kezelni.
- Az ügyfelek és szolgáltatók között működik az ajánlatkérés és ajánlatadás.
- A foglalások kezelhetők.
- A felhasználók képesek kommunikálni egymással.
- Az értékelési rendszer működik.
- Az adminisztrátorok képesek felügyelni a platformot.
- A rendszer megfelelően kezeli a jogosultságokat és a személyes adatokat.
- A webalkalmazás különböző eszközökön is használható.
- A rendszer átlátható, megbízható és továbbfejleszthető.

---

## 17. Összegzés

A ServiBe egy olyan online szolgáltatókereső és szolgáltatáskezelő platform, amely egy helyen biztosítja a szolgáltatók bemutatkozását, a szolgáltatások keresését, az ajánlatkérést, az időpontfoglalást, a kommunikációt és az értékelést.

A projekt célja egy olyan rendszer létrehozása, amely mind az ügyfelek, mind a szolgáltatók számára egyszerűbbé és átláthatóbbá teszi a szolgáltatásokkal kapcsolatos ügyintézést.

A ServiBe hosszú távon egy Magyarországon használható, bővíthető és üzletileg is fenntartható platformként kíván működni.

**ServiBe – Találd meg. Foglald le. Intézd.**
