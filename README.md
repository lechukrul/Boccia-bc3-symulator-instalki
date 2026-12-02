# Symulator bocci BC3

## Pobieranie

**[➜ Pobierz najnowszą wersję](https://github.com/lechukrul/Boccia-bc3-symulator-instalki/releases/latest)** — na stronie wydania, w sekcji „Assets”, wybierz plik dla swojego systemu:

| System | Plik |
|---|---|
| Windows | `Boccia-BC3-Simulator-…-win-x64.exe` |
| macOS | `Boccia-BC3-Simulator-…-mac-universal.dmg` |
| Ubuntu, Debian, Mint | `Boccia-BC3-Simulator-…-linux-amd64.deb` |
| inne Linuxy | `Boccia-BC3-Simulator-…-linux-x86_64.AppImage` |

Symulator 3D do treningu bocci w kategorii BC3 (gra z rampą). Nie wyrzuca się bili
ręką: ustawia się rampę i puszcza bilę z wybranej wysokości rynny, a dalej bila
toczy się po parkiecie i zderza z innymi bilami według fizyki.

Program działa bez internetu i bez zakładania konta. Wszystkie ustawienia
(zestaw bil, pomiary kalibracji, wyniki ćwiczeń) zapisują się na Twoim komputerze.

## Instalacja

Program nie ma płatnego podpisu cyfrowego, więc system przy pierwszym
uruchomieniu ostrzeże, że aplikacja pochodzi od nieznanego wydawcy. To normalne.

### Windows

1. Uruchom plik `Boccia-BC3-Simulator-…-win-x64.exe`.
2. Jeśli pojawi się niebieskie okno „System Windows ochronił ten komputer”,
   kliknij **Więcej informacji** → **Uruchom mimo to**.
3. Przejdź przez instalator. Symulator uruchomisz skrótem na pulpicie
   „Boccia BC3 Simulator”.

### macOS

1. Otwórz plik `Boccia-BC3-Simulator-…-mac-universal.dmg` i przeciągnij ikonę
   symulatora do folderu **Aplikacje**.
2. Uruchom symulator z Aplikacji. System go zablokuje — kliknij **Gotowe**.
3. Wejdź w **Ustawienia systemowe → Prywatność i ochrona**, przewiń w dół
   i przy komunikacie o symulatorze kliknij **Otwórz mimo to**, potem potwierdź.
   Od tej pory program uruchamia się normalnie.

Jeśli macOS pisze, że aplikacja „jest uszkodzona”, otwórz Terminal i wpisz:

    xattr -cr "/Applications/Boccia BC3 Simulator.app"

### Linux

- **Ubuntu, Debian, Mint:** zainstaluj plik `.deb` (dwuklik albo
  `sudo apt install ./Boccia-BC3-Simulator-…-linux-amd64.deb`). Symulator pojawi
  się w menu aplikacji.
- **Inne dystrybucje:** pobierz plik `.AppImage`, nadaj mu prawo uruchamiania
  (Właściwości → „Pozwól na uruchamianie jako program” albo
  `chmod +x Boccia-BC3-Simulator-*.AppImage`) i uruchom go.

### Jeśli masz starszą wersję

Program nazywał się wcześniej „Symulator bocci BC3”, teraz nazywa się
„Boccia BC3 Simulator”. Twój zestaw bil, pomiary i wyniki ćwiczeń zostają.
Na Windows nowa wersja zastępuje starą i ma skrót na pulpicie pod nową nazwą.
Na macOS w Aplikacjach zostaje stara „Symulator bocci BC3” — możesz ją usunąć.

## Jak działa symulator

Cały program obsługuje się **przyciskami na pasku na dole ekranu** — wystarczy
myszka (zawodnik, dla którego powstał, steruje myszką za pomocą głowy).
Klawiatura nie jest potrzebna.

**Rzut**

1. **Ustaw rampę w polu wyrzutu** — „pozycja statywu” (strzałki) przesuwa
   rampę, „obrót statywu” obraca całą rampę, a „obrót dzioba” kręci samą rynną
   (podstawa stoi, wylot zatacza łuk). Kliknięcie to mały krok, przytrzymanie
   przycisku — ruch ciągły, który powoli przyspiesza.
2. **Wybierz dostawki** (1–3) — im dłuższa rampa, tym mocniej można rzucić.
   Przy rampie z jedną długą dostawką tego wyboru nie ma. Przy rampie
   koreańskiej: 1 = sama długa dostawka, 2 = krótka i długa.
3. **Wybierz punkt puszczenia** — oznaczenia na rynnie (dziób 1–10, A–D,
   „prawie góra”, „góra”, na dostawce 1–9, A–C; na długiej dostawce 1–39;
   na rampie koreańskiej każda kreska: dziób 1; 1,25; 1,5 … 6,75, dostawka
   1 … 7). Wyżej = szybciej i dalej.
4. **Wybierz bilę** — kolor (czerwona / niebieska / jack) i konkretną bilę
   z zestawu. Bile różnią się twardością (od super miękkiej do super twardej),
   co zmienia toczenie i zderzenia — miękką bilę mocny rzut potrafi przeskoczyć.
5. Kliknij czerwony przycisk **PUŚĆ BILĘ**.

Panel po prawej pokazuje ustawienie rampy, wybraną bilę i odległości bil
od jacka.

**Kamera** — „zza rampy” (jak widzi zawodnik), „z góry” albo „swobodna”;
strzałki przesuwają widok, „+” i „−” przybliżają. „Podgląd jacka” po rzucie
pokazuje w rogu ekranu okolicę jacka z góry.

**Tryby gry**

- **Trening** (start programu) — rzucasz dowolnie wiele bil; „cofnij bilę”
  zdejmuje ostatnią, „wyczyść” — wszystkie.
- **Mecz** — 4 endy, dwie rampy (czerwona i niebieska), jedna osoba rzuca za
  obie strony. Program pilnuje kolejki (rzuca strona dalsza od jacka) i po
  każdym rzucie pokazuje, jaki byłby wynik endu. Przycisk „pomiary” pokazuje
  tabelę dla bil gracza, który teraz rzuca: na ile metrów leci każda bila
  z każdego oznaczenia na rampie (licząc od końca rampy). Gwiazdka (*) –
  odległość zmierzona w kalibracji; bez gwiazdki – odległość wyliczona przez
  program. Podświetlony wiersz – oznaczenie ustawione teraz na rampie.
- **Perfekty** — ćwiczenie: jack i jedna bila, celem jest położyć ją tuż przy
  jacku tak, żeby zasłonić go przeciwnikowi. Każdy rzut dostaje ocenę w %.

**Zestaw bil i kalibracja**

- „Zestaw bil” — tu nadajesz nazwy swoim 13 bilom i ustawiasz ich twardość.
- „Kalibracja” — dla symulowania własnych bil: rzucasz prawdziwą bilą
  z danego punktu rampy i wskazujesz w programie, gdzie się zatrzymała.
  Symulator dopasowuje do tego toczenie tej bili. Bez kalibracji działają
  ustawienia domyślne.
- Zestaw, pomiary i wyniki ćwiczeń można zapisać do pliku i wczytać na innym
  komputerze. Przy zapisie zestawu i pomiarów otwiera się okno, w którym
  wybierasz folder i nazwę pliku. Nazwa wczytanego lub zapisanego zestawu jest
  widoczna w panelu „zestaw bil”, a w panelu kalibracji widać, dla którego
  zestawu są pomiary.

**Rampa — dopasowanie do Twojej rampy**

Przycisk „rampa” na pasku otwiera ustawienia rampy (tylko w treningu).

Na górze wybierasz rampę najbardziej podobną do swojej:

- **z krótkimi dostawkami** — dziób i 1–3 krótkie dostawki; oznaczenia ma tylko
  najwyższa dostawka,
- **z długą dostawką** — dziób i jedna długa dostawka (180 cm) z oznaczeniami
  1–39 co 4,5 cm na całej długości,
- **koreańska** — drewniana rampa: dziób z oznaczeniami 1–6,75 i długa
  dostawka 1–7. Bilę puszcza się z każdej kreski (co 2,5 cm: 1; 1,25;
  1,5; 1,75; 2…). Krótką dostawkę zakładasz albo nie — tylko podnosi długą
  (na pasku: 1 albo 2 dostawki).

Każda rampa pamięta swoje ustawienia i swoje pomiary kalibracji — po
przełączeniu na drugą i z powrotem ustawienia i pomiary wracają (liczbę
dostawek trzeba ustawić od nowa). Plik pomiarów zapisany dla drugiej rampy
sam na nią przełącza. Potem możesz:

- zmienić liczbę poziomów na dziobie i na dostawce z poziomami — „+” dokłada
  poziom na górze w ustawionym odstępie, „−” zdejmuje najwyższy — i nadać
  poziomom własne nazwy (pola z numerami, od dołu),
- „wyczyść poziomy” zostawia na odcinku jeden poziom; kolejne dodajesz „+”
  i nazywasz od nowa,
- jeśli Twoja rampa ma numerację ciągłą (od dzioba aż do końca dostawki:
  1, 2, 3…), ustaw liczbę poziomów na dziobie i kliknij „numeracja ciągła” —
  program ponumeruje dziób od 1 i dołoży na dostawce tyle poziomów, ile się
  na niej zmieści, z kolejnymi numerami,
- jeśli zmierzysz swoją rampę taśmą — wpisać wymiary w cm: gdzie jest pierwszy
  poziom, odstęp między poziomami, długość dzioba i dostawki, wysokość górnego
  końca dzioba nad podłogą. Pól, których nie zmierzysz, nie ruszaj — zostają
  wartości modelu. Przytrzymanie −/+ zmienia wartość coraz szybciej.

Zmiana liczby poziomów przesuwa poziomy, więc pomiary kalibracji z tego
odcinka przestają pasować — program zapyta, czy je usunąć. Zmiana nazw
i wymiarów pomiarów nie usuwa. „Przywróć ustawienia modelu” cofa wszystkie
zmiany. Ustawienia rampy można zapisać do pliku i wczytać na innym komputerze
(plik pamięta, która to rampa, i sam ją wybiera) —
na nowym komputerze wczytaj najpierw rampę, potem pomiary (pomiary wczytają się
tylko przy takiej samej liczbie poziomów, przy jakiej je zapisano).
