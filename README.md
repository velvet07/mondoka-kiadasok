# Mondóka

**Mondd ki, és már ott is van.** Mondóka egy magyar diktálóalkalmazás Windowsra (és Androidra): nyomva tartod a gombot, beszélsz, elengeded, és a szöveg bekerül oda, ahol a kurzor áll. Levélbe, chatbe, dokumentumba, böngészőbe, bármilyen programba.

### [⬇ A legújabb verzió letöltése](https://github.com/velvet07/mondoka-kiadasok/releases/latest)

A kiadás oldalán az **Assets** alatt a `Mondoka-Setup-<verzió>.exe` fájl kell. (A mellette álló „Source code” linkeket a GitHub minden kiadáshoz automatikusan hozzáadja; ebben a repóban csak ez a leírás van, az alkalmazás forráskódja nem.)

---

## Mit tud?

- **Diktálás bárhová.** Ahol írni tudsz, oda diktálni is: a szöveg a kurzor helyére kerül.
- **Gyors.** A felvétel már beszéd közben megy a felismerőhöz, így az elengedés után a szöveg szinte azonnal megjelenik (a saját tesztünkben 18 diktálás mediánja 0,18 másodperc volt).
- **Magyar felismerés.** A szövegfelismerést az ElevenLabs élő beszédfelismerése végzi, a töltelékszavak („öö”, „hát”) nélkül.
- **Saját szótár.** Nevek, cégnevek, szakszavak, amiket mindig jól akarsz látni. Cserék is megadhatók (pl. egy rövidítésből a teljes forma).
- **Tanul a javításaidból.** Ha egy diktált szót utólag kijavítasz, Mondóka csendben felveszi a szótárba, és legközelebb már ezt a formát várja.
- **Kéz nélküli mód.** Hosszabb szöveghez nem kell nyomva tartani a gombot: egy gomb indít, egy újabb leállít.
- **Előzmények.** Az utolsó 7 nap diktálásai egy listában, dupla kattintással vágólapra másolhatók.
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
3. Első indításkor megnyílik a beállítás: add meg a saját **ElevenLabs API-kulcsodat**. Mondóka egy próbakapcsolattal ellenőrzi (hangot nem küld).
4. Kész. A tálcán megjelenik a Mondóka ikonja.

Ha más diktálóprogram is fut, és ugyanazt a gombot használja, az egyiknél állítsd át a gombot, különben mindkettő elkapja.

## Mibe kerül?

Maga az alkalmazás nem kér előfizetést. A felismerést a saját ElevenLabs-fiókod végzi, a díjat az ElevenLabs számolja el a feldolgozott hang hossza szerint. Mondóka a kezdőlapon mutatja a havi becsült költséget.

## Adatok és adatvédelem

- A hang csak a felismeréshez megy az ElevenLabs-hoz, máshová nem.
- Az API-kulcs titkosítva van a gépeden (Windows DPAPI): másik felhasználó vagy másik gép nem tudja visszafejteni.
- Az előzmények csak a gépeden vannak, 7 napig. Hangot csak a sikertelen diktálásokból tart meg (az újrapróbáláshoz), szintén 7 napig.
- A napló időzítéseket és hibákat ír, a diktált szöveget nem.

## Android

Az Android-változat egy lebegő mikrofongombot mutat, amikor egy szövegmezőbe koppintasz: koppintás indít és leállít, nyomva tartva addig vesz, amíg nyomod. A szöveg a kurzor helyére kerül.

1. A [kiadások](https://github.com/velvet07/mondoka-kiadasok/releases) közül a legfrissebb `android-v…` kiadásnál töltsd le a `Mondoka-android-<verzió>.apk` fájlt, és nyisd meg a telefonon. (Az „Assets” alatti „latest” jelölés a Windows-telepítőé.)
2. Ha a telepítés „Az alkalmazás nincs telepítve” hibával megáll, a Play Áruházban a Play Protect ellenőrzését kell egy időre kikapcsolni.
3. Az alkalmazásban a Kezdőlap mutatja, mi hiányzik még: API-kulcs, akadálymentesítési szolgáltatás, mikrofon, akkumulátor-kivétel.
4. Új verziónál a Mondóka értesítést küld, és a Kezdőlapon egy gombbal frissít. Az első frissítéskor a telefon egyszer engedélyt kér, hogy a Mondóka telepíthessen.

## Rendszerigény

- Windows 10 vagy 11, 64 bites, vagy Android 10 vagy újabb
- Mikrofon és internetkapcsolat
- ElevenLabs-fiók API-kulccsal

---

## Változásnapló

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
