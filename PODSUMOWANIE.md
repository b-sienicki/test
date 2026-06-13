# Podsumowanie projektu - Gra RPG (Java)

Prosta gra RPG w Javie pokazująca podstawy programowania obiektowego:
dziedziczenie, klasy abstrakcyjne, interfejsy, polimorfizm, wyjątki własne,
typy wyliczeniowe (enum), serializację i interfejs graficzny w Swingu.
Całość po polsku, walka turowa, sterowana z okna.

---

## 1. Struktura pakietów

| Pakiet | Co zawiera |
|---|---|
| `gra` | `Main` (start aplikacji) i `GraGUI` (całe okno gry) |
| `npc` | Postacie gracza: `Postac` (abstrakcyjna) -> `Barbarzynca`, `Lucznik` |
| `potwory` | Przeciwnicy: `Potwor` -> `Hydra` (abstrakcyjna) -> `HydraLatajaca`, `Pirohydra` |
| `items` | Przedmioty: `Przedmiot` (abstrakcyjna) -> `Bron`, `Zbroja` + enum `TypBroni` |
| `resources` | `Walczacy` (interfejs walki) i `WyjatekBrakuMiejsca` (wyjątek własny) |

## 2. Hierarchie klas

```
Walczacy (interfejs)            Przedmiot (abstrakcyjna)
   ^                                ^
   |                                |-- Bron   (ma TypBroni: LUK / INNA)
Postac (abstrakcyjna)               |-- Zbroja (ma poziom ochrony)
   |-- Barbarzynca  (walczy dwiema broniami)
   |-- Lucznik      (strzela z luku, liczy strzaly)

Potwor (implementuje Walczacy)
   |-- Hydra (abstrakcyjna, ma glowy)
        |-- HydraLatajaca  (atak z powietrza, polowa obrazen w obrone)
        |-- Pirohydra      (co 3 atak zieje ogniem)
```

Gracz (`Postac`) i potwory (`Potwor`) walczą przez wspólny interfejs `Walczacy`,
dlatego ten sam kod walki w GUI działa na każdym rodzaju przeciwnika.

## 3. Jak działa gra (przepływ rozgrywki)

1. **Wybierz postac** - wybierasz klasę i imię, dostajesz 50 zlota i startowy
   sprzęt do plecaka (broń + zbroja).
2. **Sklep** - kupujesz lepszy sprzęt; trafia on do plecaka (nie zakłada się sam).
3. **Zaloz ekwipunek** - zakłada broń i zbroję z plecaka. Stary sprzęt wraca do plecaka.
4. **Plecak** - pokazuje pełny ekwipunek: założony sprzęt + zawartość plecaka.
5. **Walka turowa** - przeciwnicy losowani są **pojedynczo**. Pokonujesz jednego,
   pojawia się kolejny losowy, aż uciekniesz albo zginiesz.

---

## 4. Najtrudniejsze linijki - co dokładnie robią

### A. Polimorfizm w walce (`GraGUI.java`)
```java
int atak = gracz.wykonajAtak(cel.getZrecznosc());
Przedmiot[] loot = cel.przyjmijAtak(atak);
```
`cel` jest typu `Potwor`, ale w rzeczywistości może to być `Goblin`, `HydraLatajaca`
czy `Pirohydra`. Java sama wybiera właściwą wersję metody (`przyjmijAtak`) w zależności
od rzeczywistego typu obiektu - to jest **polimorfizm**. Dzięki temu nie ma żadnych
`if`-ów sprawdzających typ przeciwnika.

### B. Przeliczanie statystyk od podstaw (`Postac.java`)
```java
protected void przeliczStatystyki() {
    silaAtaku = sila + (bronWReku != null ? bronWReku.uzyjPrzedmiotu() : 0);
    poziomOchrony = zrecznosc + (zbrojaNaCiele != null ? zbrojaNaCiele.getOchrona() : 0);
}
```
Statystyki bojowe liczymy zawsze **od zera**: bazowa siła/zręczność plus bonus z
aktualnie założonego sprzętu. Zapis `warunek ? a : b` to operator trójargumentowy -
skrócony `if`: jeśli broń jest założona, dodaj jej obrażenia, w przeciwnym razie 0.
Dzięki temu zmiana broni nie zostawia "doliczonych" starych bonusów (wcześniejszy błąd:
każde założenie mnożyło siłę razy 2 w nieskończoność).

### C. Zakładanie broni z zamianą (`Postac.java`)
```java
public void wezBronDoReki() {
    for (int i = 0; i < ekwipunek.length; i++) {
        if (ekwipunek[i] instanceof Bron) {
            Bron nowa = (Bron) ekwipunek[i];
            ekwipunek[i] = bronWReku;   // stara bron wraca do plecaka
            bronWReku = nowa;
            przeliczStatystyki();
            return;
        }
    }
}
```
Szukamy w plecaku pierwszej broni (`instanceof` sprawdza typ, `(Bron)` rzutuje).
Kluczowa jest **zamiana**: do slotu po nowej broni wstawiamy starą broń z ręki
(`ekwipunek[i] = bronWReku`), a nową bierzemy do ręki. Dzięki temu nic nie ginie -
to naprawia błąd, w którym kupiona broń znikała z plecaka i nie było jej widać.

### D. Polimorficzny opis dodatkowej broni (`Postac.java` + `Barbarzynca.java`)
```java
// Postac - wersja domyslna
protected String opisDodatkowejBroni() { return ""; }

// Barbarzynca - nadpisana, pokazuje druga bron
@Override
protected String opisDodatkowejBroni() {
    return "Druga bron: " + (bronWDrugiejRece == null ? "brak" : bronWDrugiejRece) + "\n";
}
```
`opisEkwipunku()` w klasie `Postac` woła `opisDodatkowejBroni()`. Zwykła postać zwraca
pusty tekst, ale `Barbarzynca` **nadpisuje** tę metodę i dokłada linijkę o drugiej broni.
To polimorfizm użyty do tego, by wspólny kod wyświetlania działał inaczej dla różnych klas -
wcześniej druga broń barbarzyńcy w ogóle nie była pokazywana.

### E. Losowanie przeciwnika i sztuczka z tablicą 1-elementową (`GraGUI.java`)
```java
final Potwor[] przeciwnik = { losujPotwora() };
...
przeciwnik[0] = losujPotwora();   // wewnatrz klasy anonimowej
```
Walka pokazuje **jednego losowego** przeciwnika naraz. Po jego pokonaniu losujemy
kolejnego (`losujPotwora()` wybiera 1 z 4 potworów przez `rand.nextInt(4)`).
Problem: klasa anonimowa (`ActionListener`) może używać tylko zmiennych `final`, a my
musimy podmieniać przeciwnika. Sztuczka: trzymamy go w **tablicy jednoelementowej** -
referencja do tablicy jest `final`, ale jej zawartość (`przeciwnik[0]`) możemy zmieniać.

### F. Mechanika głów hydry (`Hydra.java`)
```java
zycieGlowy -= obrazenia;
while (zycieGlowy <= 0 && iloscGlow > 0) {
    iloscGlow--;
    zycieGlowy += ZYCIE_NA_GLOWE;
}
```
Hydra ma kilka głów (`iloscGlow`), każda ma 10 punktów życia. Gdy życie aktualnej głowy
spadnie do zera, pętla `while` odcina głowę (`iloscGlow--`) i przenosi nadwyżkę obrażeń
na następną (`zycieGlowy += 10`). Jednym ciosem można ściąć kilka głów, stąd pętla, a nie `if`.
Siła ataku hydry zależy od liczby głów, więc im więcej ściętych, tym słabiej atakuje.

### G. Hydra latająca - delegacja do klasy nadrzędnej (`HydraLatajaca.java`)
```java
@Override
public Przedmiot[] przyjmijAtak(int obrazenia) {
    return super.przyjmijAtak(obrazenia / 2);
}
```
Latająca hydra jest trudniejsza do trafienia, więc otrzymuje tylko **połowę** obrażeń.
`super.przyjmijAtak(...)` woła normalną logikę z klasy `Hydra` (odcinanie głów),
ale wcześniej dzieli obrażenia przez 2.

### H. Pirohydra - atak co trzecią turę (`Pirohydra.java`)
```java
ktoryAtak++;
if (ktoryAtak % 3 == 0) {
    return stozekOgnia();   // 20 obrazen
}
return super.wykonajAtak(poziomOchronyPrzeciwnika);
```
`ktoryAtak % 3 == 0` jest prawdziwe co trzeci atak (3, 6, 9...). Wtedy pirohydra zieje
ogniem za 20, a w pozostałych turach atakuje normalnie. `%` to reszta z dzielenia.

### I. Konwersja listy na tablicę (`Potwor.java`)
```java
protected Przedmiot[] zwrocLup() {
    if (!lup.isEmpty()) return lup.toArray(new Przedmiot[0]);
    return null;
}
```
Łup trzymany jest w `List<Przedmiot>`, a interfejs `Walczacy` wymaga tablicy `Przedmiot[]`.
`toArray(new Przedmiot[0])` zamienia listę na tablicę właściwego typu.

### J. Wyjątek własny i odzyskiwanie po błędzie (`Postac.java` + `GraGUI.java`)
```java
// Postac: gdy plecak pelny - zglos wyjatek
throw new WyjatekBrakuMiejsca("Zbyt maly ekwipunek...", ekwipunek.length);

// GraGUI: zlap go zamiast wywalac program
} catch (WyjatekBrakuMiejsca e) {
    gracz.dodajZloto(cena);   // zwrot zlota za zakup
    log("Brak miejsca w plecaku - zloto zwrocone.");
}
```
`WyjatekBrakuMiejsca` to **własna klasa wyjątku** (dziedziczy po `Exception`).
Gdy w plecaku brakuje miejsca, metoda go "rzuca", a GUI go "łapie" i reaguje
(np. zwraca złoto za zakup) - program nie wywala się, tylko obsługuje błąd.

### K. Walka dwiema broniami (`Barbarzynca.java`)
```java
if (czyMaBronWRece())        obrazenia += bronWReku.uzyjPrzedmiotu()        + (rand.nextInt(3) - 1);
if (czyMaBronWDrugiejRece()) obrazenia += bronWDrugiejRece.uzyjPrzedmiotu() + (rand.nextInt(3) - 1);
```
Barbarzyńca sumuje obrażenia z obu broni. `rand.nextInt(3) - 1` daje losowo -1, 0 lub +1,
żeby trafienia nie były zawsze identyczne.

---

## 5. Po co jest `Serializable`? (serializacja = zapis/odczyt gry)

```java
public abstract class Postac implements Walczacy, Serializable { ... }
public abstract class Przedmiot implements Serializable { ... }

// zapis - GraGUI.zapisz()
ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("zapis.ser"));
oos.writeObject(gracz);

// odczyt - GraGUI.wczytaj()
gracz = (Postac) ois.readObject();
```

**Serializacja** to zamiana obiektu (z całą jego zawartością: statystyki, złoto, broń,
zbroja, plecak) na ciąg bajtów, który można zapisać do pliku, a potem odtworzyć.

- `Serializable` to **interfejs znacznikowy** - nie ma żadnych metod do napisania.
  Jest tylko "etykietą" mówiącą Javie: "ten obiekt wolno zapisać do pliku".
- Gdyby `Postac` go nie implementowała, `writeObject(gracz)` rzuciłby
  `NotSerializableException`.
- Ważne: zapisując gracza, Java zapisuje też **wszystko, co on trzyma** - dlatego
  `Przedmiot`, `Bron` i `Zbroja` również muszą być `Serializable`. Inaczej zapis
  postaci z mieczem w plecaku by się nie udał.
- `writeObject` zapisuje cały obiekt jedną komendą, a `readObject` go odtwarza.
  `(Postac)` to rzutowanie - `readObject` zwraca ogólny `Object`, więc musimy
  powiedzieć Javie, że to konkretnie `Postac`.
- Plik zapisu to `zapis.ser` (rozszerzenie `.ser` od "serialized").

Bez `Serializable` musielibyśmy ręcznie zapisywać i wczytywać każde pole z osobna -
serializacja robi to automatycznie.

---

## 6. Najważniejsze elementy OOP w jednym miejscu

- **Klasa abstrakcyjna**: `Postac`, `Hydra`, `Przedmiot` - nie da się ich stworzyć
  bezpośrednio, służą jako wspólna baza.
- **Interfejs**: `Walczacy` - wspólny kontrakt walki dla gracza i potworów.
- **Dziedziczenie**: `Barbarzynca`/`Lucznik` z `Postac`, `Pirohydra` z `Hydra` z `Potwor`.
- **Polimorfizm**: ta sama metoda (`wykonajAtak`, `przyjmijAtak`, `opisDodatkowejBroni`)
  zachowuje się inaczej zależnie od klasy obiektu.
- **Przeciążanie konstruktorów**: np. `Bron` (z typem broni i bez).
- **Wyjątek własny**: `WyjatekBrakuMiejsca`.
- **Enum**: `TypBroni` (LUK / INNA).
- **Serializacja**: zapis/odczyt gracza do pliku `zapis.ser`.

## 7. Jak uruchomić

```powershell
javac -encoding UTF-8 -d bin (Get-ChildItem -Recurse src -Filter "*.java" | Select-Object -ExpandProperty FullName)
java -cp bin gra.Main
```
