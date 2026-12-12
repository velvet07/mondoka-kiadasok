# Mondóka

**Mondd ki, és már ott is van.** Mondóka egy magyar diktálóalkalmazás Windowsra, Androidra és Macre (béta): nyomva tartod a gombot, beszélsz, elengeded, és a szöveg bekerül oda, ahol a kurzor áll. Levélbe, chatbe, dokumentumba, böngészőbe, bármilyen programba.

## ⬇ Letöltés

| Rendszer | Fájl |
|---|---|
| **Windows** | [Mondoka-Setup-0.1.37.exe](https://github.com/velvet07/mondoka-kiadasok/releases/download/v0.1.37/Mondoka-Setup-0.1.37.exe) |
| **Android** | [Mondoka-android-0.1.25.apk](https://github.com/velvet07/mondoka-kiadasok/releases/download/android-v0.1.25/Mondoka-android-0.1.25.apk) |
| **Mac (béta)** | [Mondoka-macOS-0.1.25.dmg](https://github.com/velvet07/mondoka-kiadasok/releases/download/macos-v0.1.25/Mondoka-macOS-0.1.25.dmg) |

A linkre kattintva a letöltés azonnal indul. A telepítés lépései lent, rendszerenként. Az összes kiadás a [kiadások](https://github.com/velvet07/mondoka-kiadasok/releases) oldalon van; ott a `.sig` fájlok a frissítő aláírás-ellenőrzéséhez kellenek, a „Source code” linkeket pedig a GitHub magától teszi minden kiadáshoz (ebben a repóban csak ez a leírás van, a forráskód nem).

---

## Mit tud?

- **Diktálás bárhová.** Ahol írni tudsz, oda diktálni is: a szöveg a kurzor helyére kerül.
- **Gyors.** A felvétel már beszéd közben megy a felismerőhöz, így az elengedés után a szöveg szinte azonnal megjelenik (a saját tesztünkben 18 diktálás mediánja 0,18 másodperc volt).
- **Magyar felismerés.** A szövegfelismerést az ElevenLabs élő beszédfelismerése végzi, a töltelékszavak („öö”, „hát”) nélkül.
- **Saját szótár.** Nevek, cégnevek, szakszavak, amiket mindig jól akarsz látni. Cserék is megadhatók (pl. egy rövidítésből a teljes forma).
- **Tanul a javításaidból.** Ha egy diktált szót utólag kijavítasz, Mondóka csendben felveszi a szótárba, és legközelebb már ezt a formát várja.
- **Kéz nélküli mód.** Hosszabb szöveghez nem kell nyomva tartani a gombot: egy gomb indít, egy újabb leállít.
- **Előzmények.** Az utolsó 7 nap diktálásai egy listában, a sor végi ikonnal egy kattintással vágólapra másolhatók.
- **Semmi nem vész el.** Ha a felismerés nem sikerül (pl. megszakad a net), a hang megmarad, és egy kattintással újrapróbálható.
- **Összesítő.** Hány szót diktáltál a hónapban, milyen tempóban, és mennyibe került.
- **Világos és sötét téma**, éles megjelenés full HD-n és 4K-n is.
- **Automatikus frissítés.** Ha új verzió jön, a tálcán szól, és egy kattintással feltelepíti magát.
- **Szótár-import a Wispr Flow-ból**, ha onnan váltasz.

## Hogyan működik?

| Művelet | Alapértelmezett gomb |
|---|---|
| Diktálás (nyomva tartva) | bal Ctrl + bal Win |
| Kéz nélküli mód (indít / leállít) | Ctrl + Win + Szóköz |
| Felvétel elvetése | Esc |
| Az utolsó szöveg újbóli beillesztése | Shift + Alt + Z |
| Az utolsó szöveg vágólapra másolása | Shift + Alt + X |

A gombok a beállításokban átállíthatók. A képernyő alján egy kis jelző mutatja, mi történik: sárga = kapcsolódik, piros = hallgat, kék = dolgozik.

## Telepítés

1. Töltsd le a `Mondoka-Setup-<verzió>.exe` fájlt a [legújabb kiadásból](https://github.com/velvet07/mondoka-kiadasok/releases/latest), és futtasd. Rendszergazdai jog nem kell.
2. A telepítő nincs digitálisan aláírva, ezért a Windows SmartScreen figyelmeztethet: **További információ** → **Futtatás mindenképp**.
3. Első indításkor megnyílik a beállítás: add meg a saját **ElevenLabs API-kulcsodat** (hogyan kapsz ilyet: [lent](#elevenlabs-api-kulcs)). Mondóka egy próbakapcsolattal ellenőrzi (hangot nem küld).
4. Kész. A tálcán megjelenik a Mondóka ikonja.

Ha más diktálóprogram is fut, és ugyanazt a gombot használja, az egyiknél állítsd át a gombot, különben mindkettő elkapja.

## ElevenLabs API-kulcs

A felismeréshez egy saját ElevenLabs-fiók és abban egy API-kulcs kell. Ugyanaz a kulcs mehet a Windows- és az Android-változatba is.

1. Regisztrálj vagy lépj be: [elevenlabs.io](https://try.elevenlabs.io/iu2dsgwqpwfa). Ez partnerlink: ha ezen keresztül regisztrálsz, a szerző jutalékot kaphat.
2. Nyisd meg az API-kulcsok oldalát: [elevenlabs.io/app/developers/api-keys](https://elevenlabs.io/app/developers/api-keys) (a menüben: **Developers** → **API Keys**).
3. Hozz létre egy új kulcsot. A jogosultságoknál a **Speech to Text** legyen engedélyezve; Mondókának más nem kell, a többit nyugodtan kikapcsolhatod.
4. A kulcsot az ElevenLabs csak egyszer mutatja meg: másold ki rögtön, és illeszd be a Mondóka beállításaiba (**Ellenőrzés és mentés**).

A kulcs olyan, mint egy jelszó: ne küldd el senkinek. Ha kiszivárgott, ugyanezen az oldalon törölheted, és csinálhatsz újat.

## Mibe kerül?

Maga az alkalmazás nem kér előfizetést. A felismerést a saját ElevenLabs-fiókod végzi, a díjat az ElevenLabs számolja el a feldolgozott hang hossza szerint. Mondóka a kezdőlapon mutatja a havi becsült költséget.

## Adatok és adatvédelem

- A hang csak a felismeréshez megy az ElevenLabs-hoz, máshová nem.
- Az API-kulcs titkosítva van a gépeden (Windows DPAPI): másik felhasználó vagy másik gép nem tudja visszafejteni.
- Az előzmények csak a gépeden vannak, 7 napig. Hangot csak a sikertelen diktálásokból tart meg (az újrapróbáláshoz), szintén 7 napig.
- A napló időzítéseket és hibákat ír, a diktált szöveget nem.

## Android

Az Android-változat egy lebegő mikrofongombot mutat, amikor egy szövegmezőbe koppintasz: koppintás indít és leállít, nyomva tartva addig vesz, amíg nyomod. A szöveg a kurzor helyére kerül.

### Telepítés

1. A telefon böngészőjében nyisd meg a [kiadásokat](https://github.com/velvet07/mondoka-kiadasok/releases), és a legfrissebb `android-v…` kiadásnál az **Assets** alatt töltsd le a `Mondoka-android-<verzió>.apk` fájlt. (A „Latest” jelölésű kiadás a Windows-telepítőé.)
2. Nyisd meg a letöltött fájlt. Ha a telefon rákérdez, engedélyezd a böngészőnek, hogy alkalmazást telepítsen („Engedélyezés ebből a forrásból”), majd lépj vissza, és nyomd meg a **Telepítés** gombot.
3. Ha a telepítés „Az alkalmazás nincs telepítve” hibával megáll: a Play Áruházban a profilképed → **Play Protect** → fogaskerék, és kapcsold ki egy időre az alkalmazások ellenőrzését. Telepítés után visszakapcsolhatod.

### Beállítás (egyszer kell)

Nyisd meg a Mondókát. A **Kezdőlapon** a „Beállításra vár” kártya sorolja fel, mi hiányzik még; ugyanez a lista a **Beállítások → Engedélyek** alatt is megvan, minden sor mellett „rendben” vagy „hiányzik” jelzéssel. Egy sorra koppintva a Mondóka a megfelelő rendszerképernyőre visz.

1. **ElevenLabs API-kulcs.** Beállítások → ElevenLabs API-kulcs: illeszd be a kulcsot (hogyan kapsz ilyet: [fent](#elevenlabs-api-kulcs)), majd **Ellenőrzés és mentés**. A kulcs titkosítva marad a telefonon.
2. **Akadálymentesítési szolgáltatás.** Ez mutatja a lebegő mikrofongombot, és ez írja be a szöveget a kurzor helyére. A megnyíló listában keresd meg a **Mondóka** sort (néha a „Letöltött alkalmazások” vagy „Telepített szolgáltatások” alatt), kapcsold be, és fogadd el a figyelmeztetést. A Mondóka a képernyő tartalmát csak a szövegmező megtalálásához használja, nem menti és nem küldi el.
   - Ha a kapcsoló szürke, vagy „Korlátozott beállítás” üzenetet kapsz (az Áruházon kívülről telepített alkalmazásoknál az Android 13-tól ez a szokásos): nyisd meg a Mondóka alkalmazásinfóját (Beállítások → Engedélyek → **Alkalmazásinfó**), a jobb felső **⋮** menüben válaszd a **Korlátozott beállítások engedélyezése** pontot, majd próbáld újra. A pontos menünév telefononként kicsit eltérhet.
3. **Mikrofon és értesítések.** Koppints a sorra, és engedélyezd mindkettőt. A mikrofon a felvételhez kell, az értesítés a hibajelzésekhez és a frissítésekhez.
4. **Akkumulátor: nincs korlátozás.** Koppints a sorra, és engedélyezd, hogy a Mondóka a háttérben is fusson. Enélkül a rendszer egy idő után leállíthatja, és eltűnik a gomb.
5. **Xiaomi, Redmi, POCO (és néhány más gyártó) telefonon** ezen felül: Alkalmazásinfó → **Automatikus indítás** bekapcsolva, és az akkumulátor-beállításnál **Nincs korlátozás**.

Ha minden sor „rendben”, koppints bármelyik alkalmazás szövegmezőjébe: megjelenik a mikrofongomb.

### Használat és beállítások

- **Koppintás** a gombra: indítja a felvételt, újabb koppintás leállítja. **Nyomva tartva** addig vesz, amíg nyomod.
- A gomb **mérete** és azok az alkalmazások, ahol **ne jelenjen meg**, a Beállítások → Buborék alatt állíthatók.
- Ugyanitt: nyelv, töltelékszavak szűrése, pont nélkül ha egy mondat, szóköz a szöveg végére, rezgés, téma.
- A **Szótár** fülön nevek, szakszavak és cserék adhatók meg, és importálhatók vagy exportálhatók.

### Frissítés

Új verziónál a Mondóka értesítést küld, és a Kezdőlapon megjelenik egy **Telepítés** gomb (kézzel is rákereshetsz: Beállítások → Névjegy, koppints a verziószámra). Az első frissítéskor a telefon egyszer engedélyt kér, hogy a Mondóka alkalmazást telepíthessen: kapcsold be az „Engedélyezés ebből a forrásból” kapcsolót, lépj vissza, és nyomd meg újra a telepítést.

## Mac (béta)

Menüsoros alkalmazás Apple processzoros (M1 vagy újabb) Macre, macOS 13 vagy újabb rendszerre. Ugyanúgy működik, mint a Windows-változat: nyomva tartod a gombot, beszélsz, elengeded, és a szöveg bekerül oda, ahol a kurzor áll.

### Telepítés

1. Töltsd le a `Mondoka-macOS-<verzió>.dmg` fájlt (link fent, a Letöltésnél). A korábbi verziók a [kiadások](https://github.com/velvet07/mondoka-kiadasok/releases) között vannak, a `macos-v…` kiadásoknál.
2. Nyisd meg a dmg-t (dupla kattintás), és a megnyíló ablakban húzd a `Mondoka.app`-ot az **Alkalmazások** mappa ikonjára (felirata: Applications). Utána a lemezt kiadhatod.
3. Első megnyitás: a macOS jelzi, hogy nem tudja ellenőrizni az alkalmazást. macOS 15-től ilyenkor nyisd meg a **Rendszerbeállítások → Adatvédelem és biztonság** oldalt, és lent kattints a **Megnyitás mindenképp** gombra. (macOS 14-en és korábbi rendszeren a Finderben **jobb klikk → Megnyitás** is elég.)
4. A Mondóka a menüsorban jelenik meg (mikrofon ikon), a Dockban nem.

### Beállítás (egyszer kell)

1. **Engedélyek** (Rendszerbeállítások → Adatvédelem és biztonság): **Mikrofon**, **Kisegítő hozzáférés** (a gyorsbillentyűhöz és a beillesztéshez) és **Bemenetfigyelés**. A Mondóka Beállítások → Engedélyek lapja mutatja, mi hiányzik, és a megfelelő oldalra visz. Ha megadás után sem működik a gyorsbillentyű, lépj ki a Mondókából, és indítsd újra.
2. **ElevenLabs API-kulcs:** menüsor ikon → Beállítások → Általános, majd **Ellenőrzés és mentés**. A kulcs a macOS Kulcskarikájába kerül.

### Használat

- **Jobb Command (⌘)** nyomva tartva: felvétel, elengedésre beilleszt.
- **Jobb Command + Szóköz:** kéz nélküli mód, újra lenyomva leáll és beilleszt. Felvétel közben az **Esc** elveti.
- A felvétel gombja a Beállításokban átállítható (jobb Option, Fn, Control+Option).
- Új verziónál a Mondóka szól, és letölti; csak ellenőrzött aláírású frissítést nyit meg.

## Rendszerigény

- Windows 10 vagy 11, 64 bites, Android 10 vagy újabb, vagy Apple processzoros Mac macOS 13-tól
- Mikrofon és internetkapcsolat
- ElevenLabs-fiók API-kulccsal

---

## Változásnapló

### 0.1.37, Android 0.1.25, Mac 0.1.25 béta (2026. december 3.)

- Mindenhol: az Előzményekből újrapróbált diktálás is beleszámít a szótár használatába, ugyanúgy, mint az élő diktálás.
- Windows: a szótár mentése nem írja felül a közben számolt használatokat; hosszú felvételnél a tartalék feltöltés több időt kap; indításkor törli a korábbi verziók ideiglenes fájljait és a régi telepítőket; első indításkor a zárolt beállításfájl nem okoz összeomlást; a már nem használt erőforrásokat felszabadítja.
- Android: a mikrofongomb ismét ráhúzható a navigációs sávra; Chrome-ban és más böngészős mezőkben rövid ideig vár a mező frissülésére, hogy a szöveg ne kerüljön be kétszer; ha az értesítéseket nem engedélyezted, már nem írja, hogy nem lehet diktálni; ha a rendszer egyszer nem engedte elindítani a mikrofont, a következő diktálás nem áll le azonnal; a szótár mentése nem írja felül a közben számolt használatokat.
- Mac: ha felvétel közben megváltozik a hangeszköz (pl. csatlakozik az AirPods), a Mondóka leállítja a felvételt, leírja a már felvett részt, és szól.

### 0.1.32, Android 0.1.15, Mac 0.1.21 béta (2026. december 3.)

- Mindenhol: egymondatos diktálásnál a mondat végén is megmarad a sorszám és a gyakori rövidítések pontja („december 3.”, „stb.”, „Kft.”); a szótár csak a szó elején álló előfordulást számolja: a „mai” már nem számít az „AI” használatának, a toldalékos „Excelben” viszont az „Excel” használatának számít.
- Windows: ha beillesztéskor még le van nyomva a Win, az Alt vagy a Shift, a Mondóka nem illeszt be, a szöveg a vágólapon marad, és szól; a főablakban fellépő váratlan hiba nem zárja be a Mondókát; a sérült beállítás-, szótár- vagy előzményfájlt félreteszi, nem írja felül; az API-kulcsba került láthatatlan karakter nem okoz összeomlást.
- Android: Android 10-en nem omlik össze megnyitáskor; jelszómezőben nem jelenik meg a mikrofongomb; a gomb a telefon elforgatása és a gomb elhúzása után is a képernyőn marad; a nyomva tartott gomb elengedése mindig leállítja a felvételt, akkor is, ha koppintással indult.
- Mac: a Beállítások szövegmezőiben működik a ⌘C, ⌘V, ⌘X, ⌘A és ⌘Z; szól, ha az API-kulcsot nem sikerül a Kulcskarikába menteni vagy onnan törölni; a Beállítások ablak frissüléskor sem dobja el a még nem mentett módosításokat.

### Mac 0.1.16 béta (2026. december 3.)

- Javítva: a Mac-változat indításkor összeomlott.
- A Mac-változat .dmg fájlként tölthető le: megnyitás után a Mondoka.app az Alkalmazások mappára húzható.

### 0.1.25, Android 0.1.10, Mac 0.1.10 béta (2026. december 2.)

- Szótár: a legutóbb felvett szó áll a lista tetején.
- Előzmények: minden sor végén másolás-ikon, egy kattintással vágólapra teszi a szöveget; a sikertelen diktálásoknál ugyanott az újrapróbálás ikon.

### 0.1.22, Android 0.1.8, Mac 0.1.8 béta (2026. december 1.)

- Új: Mac-változat (béta), Apple processzoros gépekre.
- Biztonságosabb frissítés: a Windows és a Mac csak a Mondóka saját aláírásával ellátott frissítést telepíti.
- Windows: ha a szöveg későn érkezik, és közben másik ablakra váltottál, nem oda illeszti be, hanem a vágólapra teszi; beragadt módosítóbillentyű (pl. Win+L után) nem indít felvételt; a gyorsbillentyű magától újraéled, ha a Windows lekapcsolta.
- Android: kijavítva egy hiba, ami miatt a rendszer leállíthatta az alkalmazást (pl. ha hívás közben nem indult a mikrofon); ha a szolgáltatás leállt, a Beállítások jelzi, mit kell tenni; a napló rögzíti, miért állt le legutóbb.
- Mindenhol: ha nem ismer fel szöveget, szól; a felvétel 10 perc után magától leáll; lemezhiba nem viheti el a szöveget.

### Android 0.1.6 (2026. november 29.)

- Az Android-változat neve is Mondóka, új ikonnal.
- Új felület a Windows mintájára: Kezdőlap (összesítő, utolsó 7 nap), Szótár, Beállítások; világos és sötét téma.
- Egymondatos diktálásnál elhagyható a záró pont (kapcsoló a beállításokban).
- Automatikus frissítés: induláskor és naponta egyszer megnézi, van-e új verzió.

### 0.1.18 (2026. november 29.)

- Az automatikus frissítés első éles próbája: a 0.1.17-ről erre a verzióra a Mondóka magától frissül. Az alkalmazásban nincs más változás.

### 0.1.17 (2026. november 28.)

Az első nyilvános kiadás.

- Az alkalmazás neve mostantól Mondóka.
- Automatikus frissítés: indulás után és naponta egyszer megnézi, van-e új verzió, és a tálcán szól.
- Új főablak: kezdőlap összesítővel és az utolsó 7 nap diktálásaival, átlátható beállítások, szerkeszthető szótár.
- Világos és sötét téma, élesen skálázódik nagy felbontáson is.
- A szótár tanul a javításaidból.
- Egymondatos diktálásnál elhagyható a záró pont (kapcsoló a beállításokban).
- A telepítő megkérdezi, induljon-e a Windows-zal, és frissítéskor leállítja a futó példányt.

---

## Felhasználási feltételek

A Mondóka elsősorban a szerző saját használatára készült, de bárki letöltheti. A letöltés és a használat a saját felelősségedre történik, és ezzel elfogadod az alábbi feltételeket.

- Az alkalmazás a jelenlegi állapotában, garancia nélkül érhető el. A szerző nem vállalja, hogy az alkalmazás hibátlanul vagy megszakítás nélkül működik, sem azt, hogy a jövőben is fejleszti vagy támogatja.
- A jogszabályok által megengedett mértékig a szerző nem felel az alkalmazás használatából eredő kárért (például elveszett vagy rossz helyre került szövegért).
- Az ElevenLabs-fiókodért, a rajta keletkező díjakért és az ElevenLabs felhasználási feltételeinek betartásáért te felelsz.
- A Mondóka nem nyílt forráskódú. Minden jog fenntartva. A benne felhasznált nyílt forráskódú összetevőkre a saját licencük vonatkozik: [Nyílt forráskódú összetevők](LICENCEK.md).
