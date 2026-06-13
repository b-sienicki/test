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

---

## 3. Najtrudniejsze linijki - co dokładnie robią

### A. Polimorfizm w walce (`GraGUI.java`)
```java
int atak = gracz.wykonajAtak(cel.getZrecznosc());
Przedmiot[] loot = cel.przyjmijAtak(atak);
```
`cel` jest typu `Potwor`, ale w rzeczywistości może to być `Goblin`, `HydraLatajaca`
czy `Pirohydra`. Java sama wybiera właściwą wersję metody (`przyjmijAtak`) w zależności
od rzeczywistego typu obiektu - to jest **polimorfizm**. Dzięki temu nie ma żadnych
`if`-ów sprawdzających typ przeciwnika.

### B. Mechanika głów hydry (`Hydra.java`)
```java
zycieGlowy -= obrazenia;
while (zycieGlowy <= 0 && iloscGlow > 0) {
    iloscGlow--;
    zycieGlowy += ZYCIE_NA_GLOWE;
}
```
Hydra ma kilka głów (`iloscGlow`), każda ma 10 punktów życia (`ZYCIE_NA_GLOWE`).
Gdy życie aktualnej głowy spadnie do zera lub poniżej, pętla `while` odcina głowę
(`iloscGlow--`) i "przenosi" nadwyżkę obrażeń na następną głowę
(`zycieGlowy += 10`). Jednym ciosem można ściąć kilka głów naraz - stąd pętla, a nie `if`.
Siła ataku hydry (`ugryzienie()`) zależy od liczby głów, więc im więcej ich ściętych,
tym słabiej hydra atakuje.

### C. Hydra latająca - delegacja do klasy nadrzędnej (`HydraLatajaca.java`)
```java
@Override
public Przedmiot[] przyjmijAtak(int obrazenia) {
    return super.przyjmijAtak(obrazenia / 2);
}
```
Latająca hydra jest trudniejsza do trafienia, więc otrzymuje tylko **połowę** obrażeń.
`super.przyjmijAtak(...)` woła normalną logikę z klasy `Hydra` (odcinanie głów),
ale wcześniej dzieli obrażenia przez 2. To pokazuje rozszerzanie zachowania rodzica
zamiast przepisywania go od nowa.

### D. Pirohydra - atak co trzecią turę (`Pirohydra.java`)
```java
ktoryAtak++;
if (ktoryAtak % 3 == 0) {
    return stozekOgnia();   // 20 obrazen
}
return super.wykonajAtak(poziomOchronyPrzeciwnika);
```
`ktoryAtak % 3 == 0` jest prawdziwe co trzeci atak (3, 6, 9...). Wtedy zamiast zwykłego
ugryzienia pirohydra zieje ogniem za 20. W pozostałych turach atakuje normalnie
(wersja z `Hydra` przez `super`). `%` to reszta z dzielenia - typowy sposób na "co N-ty raz".

### E. Konwersja listy na tablicę (`Potwor.java`)
```java
protected Przedmiot[] zwrocLup() {
    if (!lup.isEmpty()) return lup.toArray(new Przedmiot[0]);
    return null;
}
```
Łup trzymany jest w `List<Przedmiot>`, a interfejs `Walczacy` wymaga zwrócenia tablicy
`Przedmiot[]`. `toArray(new Przedmiot[0])` zamienia listę na tablicę właściwego typu
(pusta tablica to tylko wzorzec typu dla Javy). Gdy potwór nie ma łupu - zwraca `null`.

### F. Wyjątek własny i odzyskiwanie po błędzie (`Postac.java` + `GraGUI.java`)
```java
// Postac: gdy plecak pelny - zglos wyjatek
throw new WyjatekBrakuMiejsca("Zbyt maly ekwipunek...", ekwipunek.length);

// GraGUI: zlap go i zaproponuj rozwiazanie
} catch (WyjatekBrakuMiejsca e) {
    // pytanie czy powiekszyc plecak, potem ponowna proba
    gracz.zwiekszWielkoscEkwipunku();
}
```
`WyjatekBrakuMiejsca` to **własna klasa wyjątku** (dziedziczy po `Exception`).
Gdy w plecaku brakuje miejsca, metoda go "rzuca", a GUI go "łapie" i pyta gracza,
czy powiększyć plecak - czyli program nie wywala się, tylko reaguje na błąd.

### G. Powiększanie tablicy ekwipunku (`Postac.java`)
```java
Przedmiot ekwTemp[] = new Przedmiot[ekwipunek.length + 5];
for (int i = 0; i < ekwipunek.length; i++) {
    ekwTemp[i] = ekwipunek[i];
}
ekwipunek = ekwTemp;
```
Tablica w Javie ma stały rozmiar, więc "powiększenie" polega na stworzeniu nowej,
większej tablicy, przepisaniu do niej starych elementów i podmianie referencji.
To ręczna wersja tego, co automatycznie robi `ArrayList`.

### H. Walka dwiema broniami (`Barbarzynca.java`)
```java
if (czyMaBronWRece()) {
    obrazenia += bronWReku.uzyjPrzedmiotu() + (rand.nextInt(3) - 1);
}
if (czyMaBronWDrugiejRece()) {
    obrazenia += bronWDrugiejRece.uzyjPrzedmiotu() + (rand.nextInt(3) - 1);
}
```
Barbarzyńca sumuje obrażenia z obu broni. `rand.nextInt(3) - 1` daje losowo -1, 0 lub +1,
żeby trafienia nie były zawsze identyczne. To **nadpisana** (`@Override`) wersja ataku -
inni gracze i potwory mają własne.

### I. Łucznik - typ broni przez enum (`Lucznik.java`)
```java
if (czyMaBronWRece() && bronWReku.getTyp() == TypBroni.LUK && iloscStrzal > 0) {
    iloscStrzal--;
    return bronWReku.uzyjPrzedmiotu() + (rand.nextInt(3) - 1);
}
```
Łucznik strzela tylko z broni typu `LUK` (enum `TypBroni`) i tylko dopóki ma strzały
(`iloscStrzal`). Po każdym strzale licznik strzał maleje. To pokazuje użycie typu
wyliczeniowego do rozróżniania broni.

### J. Zapis i odczyt gry - serializacja (`GraGUI.java`)
```java
ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(PLIK_ZAPISU));
oos.writeObject(gracz);
...
gracz = (Postac) ois.readObject();
```
`writeObject` zapisuje cały obiekt gracza (ze statystykami, złotem, plecakiem) do pliku,
a `readObject` go odczytuje. Działa, bo `Postac`, `Przedmiot` i ich podklasy
implementują `Serializable`. `(Postac)` to rzutowanie - `readObject` zwraca `Object`,
więc trzeba powiedzieć Javie, jaki to typ.

### K. Start aplikacji w wątku Swing (`Main.java`)
```java
SwingUtilities.invokeLater(new Runnable() {
    public void run() { new GraGUI(); }
});
```
Okno tworzone jest w specjalnym wątku graficznym Swinga (EDT) - tak nakazuje dokumentacja,
żeby interfejs działał poprawnie. `new Runnable(){...}` to klasa anonimowa - tworzymy
obiekt z metodą `run()` bez nadawania mu osobnej nazwy.

---

## 4. Najważniejsze elementy OOP w jednym miejscu

- **Klasa abstrakcyjna**: `Postac`, `Hydra`, `Przedmiot` - nie da się ich stworzyć
  bezpośrednio, służą jako wspólna baza.
- **Interfejs**: `Walczacy` - wspólny kontrakt walki dla gracza i potworów.
- **Dziedziczenie**: `Barbarzynca`/`Lucznik` z `Postac`, `Pirohydra` z `Hydra` z `Potwor`.
- **Polimorfizm**: ta sama metoda `wykonajAtak`/`przyjmijAtak` zachowuje się inaczej
  zależnie od klasy obiektu.
- **Przeciążanie konstruktorów**: np. `Bron` (z typem broni i bez).
- **Wyjątek własny**: `WyjatekBrakuMiejsca`.
- **Enum**: `TypBroni` (LUK / INNA).
- **Serializacja**: zapis/odczyt gracza do pliku `zapis.ser`.

## 5. Jak uruchomić

```powershell
javac -encoding UTF-8 -d bin (Get-ChildItem -Recurse src -Filter "*.java" | Select-Object -ExpandProperty FullName)
java -cp bin gra.Main
```
