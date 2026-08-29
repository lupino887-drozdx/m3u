# ROAD 88

Arcadowa gra samochodowa z widoku z gory. Jeden samodzielny plik HTML,
bez zaleznosci, bez bibliotek, bez serwera. Silnik, grafika i fizyka
napisane od zera w czystym JavaScripcie.

Kod gry to **road88.html**, jeden plik.

---

## 1. Uruchomienie

Dwuklik na `road88.html`. To wszystko.

Gra dopasowuje sie do rozmiaru okna, wiec dziala tak samo na monitorze i na
telefonie. Rekord zapisuje sie w pamieci przegladarki pod kluczem
`road88_hi`, z cichym fallbackiem do pamieci sesji, gdyby zapis byl
zablokowany. Klawisz F albo przycisk na pasku wlacza pelny ekran.

---

## 2. Sterowanie

| Wejscie | Akcja |
|---|---|
| Strzalki / WASD | skrecanie, gaz (gora), hamulec (dol) |
| Spacja | reczny hamulec, czyli drift. Na ekranie tytulowym i po przegranej: start |
| Enter, P | pauza |
| F | pelny ekran |
| M | wyciszenie |
| Dotyk: przyciski ◀ ▶ (lewy kciuk) | skrecanie |
| Dotyk: GAZ (prawy kciuk) | gaz na przytrzymanie |
| Dotyk: HAM | hamulec |
| Dotyk: DRIFT | reczny na przytrzymanie |
| Dotkniecie ekranu tytulowego / koncowego | start / restart |
| Dotkniecie ekranu pauzy | wznowienie |
| Przyciski II / DZW / FULL (gora-prawo) | pauza, wyciszenie, pelny ekran |

Sterowanie dotykowe opiera sie na Pointer Events, wiec ta sama sciezka kodu
obsluguje palec, rysik i mysz - dziala na telefonie, tablecie i na PC z
ekranem dotykowym. `setPointerCapture` gwarantuje, ze puszczenie palca
zawsze trafia w ten sam przycisk, nawet gdy kciuk zjedzie poza jego obszar
(bez tego przycisk potrafil zostac wcisniety na stale). Panel dotykowy
pokazuje sie automatycznie na ekranach dotykowych i tylko w trakcie jazdy.

---

## 3. Jak zbudowany jest silnik

### 3.1 Renderowanie

Swiat rysowany jest do **bufora o niskiej rozdzielczosci** (`bcv`, 320 px
szeroki, wysokosc dopasowana do proporcji okna), ktory nastepnie jest
skalowany na caly ekran (`cv`) z wylaczonym wygladzaniem (`imageSmoothingEnabled
= false`), co daje ostre, pikselowe kraty na drodze.

Cząstki, opady (deszcz/piasek/liscie/zarodniki), dym i konfetti odznak sa
rysowane bezposrednio na `cv` w rozdzielczosci natywnej ekranu, juz po
przeskalowaniu bufora swiata - dzieki temu drobne efekty pozostaja ostre
nawet gdy swiat jest mocno powiekszony.

Uklad (`layout()`) przelicza sie przy starcie i przy kazdej zmianie rozmiaru
okna. Skala swiata (`PPU`) musi spelnic dwa warunki naraz:

```
PPU = min(BH / VIEW_V, BW / VIEW_H)     // VIEW_V = 34, VIEW_H = 25
```

czyli pionowo widac co najmniej 34 jednostki drogi przed soba, a poziomo
miesci sie cala jezdnia razem z poboczem. Liczenie samego `BH/34` (jak bylo
wczesniej) na wysokim ekranie telefonu dawalo jezdnie SZERSZA niz bufor i
auto gracza wyjezdzalo poza krawedz ekranu.

### 3.2 Udawana trzecia wymiarowosc

Kamera patrzy pionowo w dol, bez perspektywy. Bryłowosc obiektow (drzew,
latarni, budynkow, ludzi) bierze sie z jednej funkcji:

```
liftPoint(sx, sy, wysokosc) -> punkt odsuniety od srodka ekranu
```

Im wyzej stoi obiekt i im dalej jego pozycja pozioma na ekranie od srodka,
tym mocniej jego "wierzcholek" (miejsce, gdzie faktycznie go rysujemy) ucieka
od srodka kadru i w gore. Efekt jest celowo lekki - to nie jest pelny
silnik 3D, tylko tani trik dajacy wrazenie bryly w plaskiej, wektorowej
grafice top-down.

**Uwaga wobec wczesniejszej wersji projektu:** ten plik NIE zawiera
pelnego silnika brył (`renderMesh`, baked-angle sprity z siedmioma/
dwudziestoma czterema klatkami, itd.) opisywanego w starszych notatkach
projektu. Wszystkie pojazdy, piesi, zwierzeta i rekwizyty sa rysowane jako
proceduralna grafika wektorowa (prostokaty, luki, elipsy) na canvasie, z
paleta i proporcjami roznymi dla kazdego typu. To swiadomy kompromis: dalej
daje 23 rozpoznawalne typy pojazdow i spojny, czytelny styl top-down, ale
bez kosztu budowania i pieczenia pelnego silnika brył. Patrz sekcja 8.

### 3.3 Droga

Droga jest prosta (`roadCenter` zwraca zero). Zmienia sie natomiast jej
szerokosc: `roadHalf(d)` to suma trzech sinusow przemnozona przez
wspolczynnik biomu, przez co liczba pasow waha sie od dwoch do szesciu.
`laneCount(d)` i `laneOffset(d, i)` licza pasy dla danej odleglosci.

---

## 4. Zawartosc gry

### 4.1 Biomy

Szesc, zmieniaja sie co trzy poziomy, w kolejnosci:

1. **AUTOSTRADA** - najszersza droga, gesty ruch, malo pieszych, kurz
2. **PRZEDMIESCIA** - zielony teren, drzewa/kwiaty/lawki, mniej ruchu
3. **CENTRUM** - szary beton, latarnie/przystanki/kioski, najwiecej pieszych
4. **NOC W CENTRUM** - ciemna paleta, deszcz, przyciemnienie ekranu
5. **PUSTYNIA** - piaskowa droga, kaktusy, burza piaskowa, krowy i slonie
6. **STREFA X** - fioletowy grunt, krysztaly, zarodniki, kosmici i potwory

Kazdy biom ma wlasna szerokosc drogi (`widthF`), gestosc ruchu (`traffic`),
gestosc pieszych (`peds`), palete kolorow i typ czastek otoczenia.

### 4.2 Pojazdy

Trzynascie parametrycznych definicji (`VEHICLE_TYPES`) pokrywajacych
dwadziescia trzy warianty kolorystyczne: sedan (kilka dlugosci i kolorow),
kombi, coupe, taksowka z zoltym nadwoziem, radiowoz z migajaca belka,
ciezarowka, autobus, karetka, woz strazacki, zolty rajdowiec, oraz motocykle
i rowery w kilku kolorach. Kazdy typ ma wlasne proporcje (`len`, `w`) i
przypisane kolory nadwozia.

Auto gracza rysowane jest osobna funkcja (`drawPlayer`), z cieniowaniem
gornej/dolnej krawedzi nadwozia, przednia szyba i reflektorami, plus
pierscieniem tarczy gdy aktywny jest perk ochronny.

### 4.3 Ruch drogowy

- Auta trzymaja swoj pas (`lane`), plynnie doganiajac wyznaczony `laneOffset`
- Gdy auto przed nimi w tym samym pasie i kierunku jest zbyt blisko,
  zwalniaja i z pewnym prawdopodobienstwem zmieniaja pas
- Kolizja gracza z pojazdem zadaje obrazenia proporcjonalne do roznicy
  predkosci; przy drugim trafieniu lub duzej roznicy predkosci pojazd
  zamienia sie w wrak i znika z ruchu
- Z naprzeciwka jedzie tylko lewy skraj jezdni (`off < -roadHalf * 0.42`),
  a gracz startuje na prawym pasie. Wczesniej oncoming byl kazdy pas na lewo
  od osi, a gracz startowal dokladnie na osi - czyli wjezdzal czolowo w ruch
  juz w pierwszej sekundzie
- Kolizja jest ZDARZENIEM, nie stanem: kazdy pojazd i rekwizyt ma wlasny
  `hitCd`, a gracz krotka nietykalnosc po zderzeniu. Bez tego ta sama
  przeszkoda zabierala zycie w kazdej klatce, czyli okolo 60 razy na sekunde,
  i gra konczyla sie po kilku sekundach bez widocznego powodu

### 4.4 Ofiary

Piesi, psy, golebie w centrum; krowy i slonie na pustyni (stoja w miejscu,
lekko sie kolysza); kosmici i potwory w Strefie X. Trafienie zostawia
czerwona (lub zielona/fioletowa dla istot pozaziemskich) plame na jezdni i
seria czastek "tryskajacych" w gore i na boki.

### 4.5 Model zniszczen

| Co | Etapy | Masa (wplyw na obrazenia/spowolnienie) |
|---|---|---|
| Trawa, kwiaty, slupki, male kaktusy/krysztaly | 1 | niska |
| Kosze, skrzynki, hydranty, lawki | 2 | srednia |
| Drzewa, latarnie, kamienie, krysztaly, przystanki, kaktusy | 3 | wysoka |
| Kioski, budynki | 6 | bardzo wysoka |
| Pojazdy (w tym gracz) | 2 trafienia = wrak / 130 hp | zalezna od predkosci |

Kazdy typ rekwizytu ma wpis w `PROP_DEF` (`stage`, `mass`, `r`) - to
jedyne miejsce, ktore trzeba zmienic, zeby dostroic twardosc obiektu.
Silne uderzenia daja odrzut kamery (`camShake`), dzwiek i odlamki
(`addDecalDebris`); przy duzej predkosci lekkie obiekty prawie nie
spowalniaja auta.

### 4.6 Perki

Osiem: paliwo, apteczka, tarcza, turbo, mnoznik punktow x2, magnes
(przyciaga inne perki), zderzak (redukuje obrazenia z kolizji z pojazdami)
i zwolnienie czasu. Paliwo ma dodatkowo wlasny staly rytm spawnu co 1500
jednostek trasy, niezaleznie od losowego generatora. Aktywne perki widac
jako kolejke pasków w prawym gornym rogu z miniaturowym paskiem czasu.

Brak paliwa nie konczy od razu gry - obniza chwilowo pulap predkosci, co
daje graczowi czas na dojechanie do kolejnej beczki z paliwem zamiast
nagle przerywac rozgrywke.

### 4.7 Kaskaderka

- **Rampy**: najazd blisko srodka daje czysty skok; najazd bokiem odpala
  pelny obrot (beczke) auta w powietrzu i bonus punktowy
- **Drift**: spacja przy predkosci > 8 j./s wlacza poslizg, licznik laduje
  boost proporcjonalny do intensywnosci skretu w trakcie slizgu; puszczenie
  spacji zamienia naladowany "driftCharge" w chwilowy przyrost predkosci i
  krotki turbo
- **Ladowanie na ofierze po skoku**: daje specjalna odznake URWANY LEB

### 4.8 Odznaki

Za serie zabojstw w krotkim oknie czasowym: HATTRICK (3), PENTA KILL (5),
MASAKRA (7), RZEZ (10). Za serie zniszczen: DEMOLKA (5), ROZBIORKA (12),
BURZYMUR (25). Specjalne: URWANY LEB (ladowanie po skoku na ofierze),
ELEPHANT KILL, MNIEJ METANU (krowa).

Kazda odznaka pojawia sie jako animowany chip w gornej czesci ekranu
(przeskalowanie z odbiciem, mala pikselowa ikonka narysowana na osobnym
canvasie) i odpala eksplozje konfetti.

### 4.9 Pasazer

Krotkie komentarze z pieciu grup (predkosc, zabojstwa, demolka, skoki,
ogolne), losowane bez powtorzen az do wyczerpania puli danej grupy.
Odzywa sie przy co czwartym zabojstwie w serii, co piatym zniszczeniu w
serii, po dluzszym locie, co ok. 2500 jednostek trasy i losowo przy jezdzie
z duza predkoscia.

---

## 5. Fizyka

- Predkosc maksymalna ok. 58 j./s (`MAXSPEED`), z nieliniowym przyrostem
  (rwie przy niskich obrotach, wolniej dochodzi blisko sufitu)
- Przechyl nadwozia (`player.roll`) to prosta sprezyna reagujaca na
  boczna predkosc, uzywana wylacznie wizualnie do lekkiego obrotu sprite'a
- Kolizje z ciezkimi obiektami daja odrzut boczny proporcjonalny do masy
  obiektu i roznicy predkosci
- **Kolizje zamiatane** (`sweptHit`): sprawdzany jest caly odcinek drogi
  przebyty w danej klatce, nie tylko koncowy punkt - bez tego przy duzej
  predkosci cienkie obiekty bylyby przeskakiwane

---

## 6. Struktura kodu

W odroznieniu od wczesniejszych notatek projektu (opisujacych podzial na
`head.html` + `body1..5.js`), ta implementacja to **pojedynczy plik**
`road88.html` z HTML/CSS na gorze i calym silnikiem w jednym bloku
`<script>`. Sekcje wewnatrz pliku sa oznaczone komentarzami-banerami w tej
kolejnosci:

```
NARZEDZIA | UKLAD EKRANU | WEJSCIE | DZWIEK | REKORD | DZIELNICE
TWARDOSC OBIEKTOW | PRZEBIEG DROGI | STAN GRY | PASAZER | ODZNAKI
SPAWNY | AKTUALIZACJA | KOLIZJE | RUCH OBIEKTOW | RENDER | HUD I EKRANY
PETLA GLOWNA
```

Nie ma zewnetrznego kroku budowania (`cat ...`) - plik jest gotowy do
uruchomienia od razu po edycji.

---

## 7. Konwencje

- Wszystkie komentarze i teksty w grze bez polskich znakow diakrytycznych,
  bo czcionka monospace w HUD-zie/canvasie ich nie renderuje poprawnie
- Kolory jako stringi hex, przetwarzane przez `hexMul`, `shadeHex`, `lerpHex`
- Nowy typ rekwizytu dodaje sie w dwoch miejscach: wpis w `PROP_DEF` oraz
  galaz wyboru koloru/ksztaltu w `drawProp`, plus regula wyboru w `spawnProp`
- Nowy typ pojazdu dodaje sie jako wpis w `VEHICLE_TYPES`

---

## 8. Znane uproszczenia i pomysly na dalej

- Brak pelnego silnika brył 3D (baked-angle sprity, obrot auta gracza o
  24 klatki, wraki obracajace sie w 12 klatkach) - swiadomie zastapiony
  wektorowa grafika top-down z lekkim trikiem `liftPoint`. Odtworzenie
  pelnego silnika z oryginalnych notatek to najwiekszy pojedynczy projekt
  rozszerzajacy ta gre
- Piesi znikaja po przejsciu na druga strone zamiast kontynuowac trase po
  chodniku poza jezdnia
- Krowy/slonie/motocykle/rowery nie maja animacji koziolkowania ani
  osobnej animacji smierci - trafienie dziala tak samo jak dla pieszych
- Brak trybu bez konca z rosnacym mnoznikiem za czysta jazde
- Dzwiek silnika to jeden oscylator z filtrem, bez zaleznosci od biegu
- Nie ma zapisu statystyk sesji poza rekordem punktowym (`road88_hi`)
- Brak menu opcji: glosnosc, czulosc sterowania, wybor biomu startowego
- Wszystko generuje sie w locie (proceduralnie) - nie ma etapu "pieczenia"
  modeli przy starcie, wiec gra jest grywalna natychmiast po zaladowaniu
