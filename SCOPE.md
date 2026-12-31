# Baza danych szkoły: zakres projektu

31 gru 2026 · @Maciej

## Temat “Baza danych szkoły”

Baza danych to elektroniczny dziennik liceum na jeden rok szkolny, w stylu aplikacji Vulcan: nauczyciele wpisują lekcje, obecności i oceny, a uczniowie widzą w jednym miejscu wszystko o swoim dniu w szkole. To temat nr 2 z listy w niezmienionej formie (przedmioty, nauczyciele, uczniowie i ich stopnie, klasy i lekcje), więc wystarczy go zarezerwować na Pegazie.

**Po co szkole taka baza.** Każda szkoła musi wiedzieć, kto jest w której klasie, kto czego i kiedy uczy, co działo się na każdej lekcji i jak radzi sobie każdy uczeń. Bez jednej bazy nauczyciel może trafić do dwóch sal naraz, ocena może zginąć, a poprawiony sprawdzian może nadpisać pierwszy wynik bez śladu. Baza zapisuje każdy fakt raz i sama pilnuje tych reguł.

**Kto z niej korzysta:**

- **Uczniowie** widzą swoje oceny, plan lekcji, frekwencję, nadchodzące sprawdziany i zadania domowe, uwagi, ogłoszenia, zastępstwa i szczęśliwy numerek.
- **Nauczyciele** wpisują temat i obecność na każdej lekcji, wystawiają i poprawiają oceny, zapowiadają sprawdziany, zadają zadania domowe i wpisują uwagi.

**Założenia i ograniczenia.** Jedno liceum, jeden rok szkolny, bez podziału klas na grupy. Oceny to zwykła skala 1 do 6, tylko oceny bieżące, bez semestrów i ocen końcowych. Rodzice, wiadomości, opłaty i stołówka są poza zakresem. Wszystkie dane są wygenerowanymi danymi testowymi.

## Ekrany

Aplikacja ma część dla ucznia, która jest głównym produktem, i mały panel nauczyciela, który dostarcza jej dane.

| Ekran | Użytkownik | Wyświetlane dane |
| --- | --- | --- |
| Strona główna | Uczeń | Dzisiejsze lekcje, szczęśliwy numerek, nowe oceny, nowe ogłoszenia, dzisiejsze zastępstwa |
| Oceny | Uczeń | Oceny z każdego przedmiotu z rodzajem, datą, nauczycielem i zwykłą średnią; poprawiona ocena pokazuje wcześniejszą wartość |
| Plan lekcji | Uczeń | Lekcje w tygodniu: godzina, przedmiot, nauczyciel, sala, z zaznaczonymi zmianami z zastępstw |
| Frekwencja | Uczeń | Każda lekcja oznaczona jako obecny, nieobecny, spóźniony lub usprawiedliwiony, z procentem obecności z każdego przedmiotu |
| Sprawdziany i zadania | Uczeń | Nadchodzące sprawdziany i zadania domowe z przedmiotem, datą i opisem |
| Uwagi | Uczeń | Uwagi nauczycieli, pozytywne lub negatywne, z datą i nauczycielem |
| Ogłoszenia | Uczeń | Ogłoszenia dla całej szkoły lub dla klasy |
| Moje lekcje | Nauczyciel | Dzisiejsze lekcje z planu i zastępstw |
| Lekcja | Nauczyciel | Wpisanie tematu i obecności dla całej klasy |
| Dziennik ocen | Nauczyciel | Dodanie lub poprawienie oceny ucznia z przedmiotu, którego uczy |
| Sprawdziany, zadania, uwagi | Nauczyciel | Zapowiedź sprawdzianu, zadanie domowe, wpisanie uwagi |

Wymóg GUI z kursu (dodawanie, edycja, usuwanie i przeglądanie jednej tabeli) pasuje do dziennika ocen nauczyciela albo do prostej listy uczniów.

## Baza danych: 21 tabel w trzech modułach

21 tabel dzieli się na trzy moduły po 7, po jednym na osobę. Moduł A to kto i co jest w szkole, moduł B to kiedy i gdzie odbywają się lekcje, a moduł C to oceny i informacje, które dostaje uczeń.

| Moduł | Tabela | Co przechowuje |
| --- | --- | --- |
| A. Osoby i struktura szkoły | person | Wspólne dane każdej osoby: imię, nazwisko, PESEL, e-mail, telefon |
| A | student | Dane tylko ucznia: klasa, numer w dzienniku |
| A | teacher | Dane tylko nauczyciela: tytuł, data zatrudnienia, klasa, której jest wychowawcą |
| A | user\_account | Login, skrót hasła, rola (uczeń lub nauczyciel) |
| A | class | Klasa, np. 2B, z profilem (mat-fiz, biol-chem) |
| A | subject | Przedmioty: matematyka, polski, angielski |
| A | classroom | Numer sali, piętro, liczba miejsc |
| B. Plan i lekcje | teaching\_assignment | Kto uczy jakiego przedmiotu w jakiej klasie i ile godzin tygodniowo |
| B | lesson\_slot | Dzwonki: lekcja 1 to 8:00 do 8:45 itd. |
| B | timetable\_entry | Przydział w danym dniu tygodnia, na danej godzinie i w sali, z datami obowiązywania od i do |
| B | lesson | Lekcja, która się odbyła danego dnia, z tematem |
| B | attendance | Każdy uczeń na każdej lekcji: obecny, nieobecny, spóźniony lub usprawiedliwiony |
| B | substitution | Lekcja prowadzona przez innego nauczyciela, przeniesiona lub odwołana |
| B | lucky\_number | Szczęśliwy numerek na dany dzień |
| C. Oceny i informacje | grade\_type | Sprawdzian, kartkówka, odpowiedź ustna, zadanie domowe, aktywność |
| C | grade | Ocena ucznia od 1 do 6 z przedmiotu, z rodzajem, datą i nauczycielem |
| C | grade\_history | Wcześniejsza wartość oceny po poprawie, z datą i powodem |
| C | test | Sprawdzian zapowiedziany dla klasy: przedmiot, data, zakres |
| C | homework | Zadanie domowe dla klasy: przedmiot, data zadania, termin, opis |
| C | remark | Uwaga nauczyciela o uczniu, pozytywna lub negatywna |
| C | announcement | Ogłoszenie dla całej szkoły lub klasy, z datą publikacji |

Kurs wymaga 8 tabel na osobę; zespół zostaje na razie przy 21 i potwierdzi to z prowadzącym. Trzy łatwe dodatkowe tabele w razie potrzeby: dni wolne, usprawiedliwienia nieobecności i oddane zadania domowe.

## Wymagania kursu

Uzgodniony zakres spełnia każde wymaganie oprócz liczby tabel. Widoki, procedury i wyzwalacze poniżej to propozycje do potwierdzenia.

| Wymaganie | Jak baza je spełnia |
| --- | --- |
| 8 tabel na osobę, co najmniej 10 w sumie | 21 tabel, 7 na osobę (patrz wyżej) |
| Atrybuty zmieniające się w czasie | timetable\_entry z datami obowiązywania od i do; grade\_history przechowuje wcześniejsze wartości ocen |
| Dziedziczenie | person jako tabela nadrzędna, student i teacher jako podrzędne, każda w osobnej tabeli |
| 10 widoków lub funkcji | Lista poniżej |
| 5 procedur składowanych | Lista poniżej, proponowanych 6 |
| 5 wyzwalaczy | Lista poniżej, proponowanych 6 |
| Strategia kopii zapasowych | Pełna kopia raz w tygodniu, różnicowa codziennie, przechowywanie 30 dni, testowe odtworzenie raz w miesiącu |
| GUI dla jednej tabeli (dodatkowe 6 pkt) | Dziennik ocen nauczyciela: dodawanie, edycja, usuwanie i przeglądanie ocen |

**Widoki i funkcje (propozycja)**

1. Plan lekcji klasy na dany tydzień z uwzględnionymi zastępstwami
2. Plan lekcji nauczyciela na dany tydzień
3. Oceny ucznia z każdego przedmiotu ze średnią
4. Funkcja: średnia ucznia z przedmiotu
5. Średnie klas z każdego przedmiotu
6. Procent obecności ucznia z każdego przedmiotu
7. Uczniowie zagrożeni: średnia poniżej 2 lub obecność poniżej 50% z któregoś przedmiotu
8. Wolne sale na danej godzinie lekcyjnej
9. Nadchodzące sprawdziany i zadania domowe klasy
10. Strona główna ucznia: dzisiejsze lekcje, nowe oceny, szczęśliwy numerek, ogłoszenia

**Procedury składowane (propozycja)**

1. Dodanie ucznia: rekordy w person, student i user\_account naraz
2. Zapisanie lekcji z obecnością całej klasy domyślnie ustawioną na obecny, żeby nauczyciel zmieniał tylko wyjątki
3. Dodanie lub poprawienie oceny z zapisem starej wartości w historii
4. Przydzielenie zastępstwa
5. Losowanie szczęśliwego numerka na dany dzień
6. Wprowadzenie nowego wpisu w planie i zamknięcie starego

**Wyzwalacze (propozycja)**

1. Ocena musi być z zakresu 1 do 6
2. Zmiana oceny zapisuje jej starą wartość w grade\_history
3. Nauczyciel nie może mieć dwóch lekcji na tej samej godzinie
4. W sali nie mogą odbywać się dwie lekcje na tej samej godzinie
5. Klasa może mieć najwyżej 3 sprawdziany w tygodniu
6. Nauczyciel może wystawić ocenę tylko z przedmiotu, którego uczy w klasie danego ucznia

## Otwarte pytania

- [ ] Zarezerwować temat 2 na Pegazie; każdy temat może mieć tylko jedna grupa. Tematy zapasowe: 4 (kino) lub 1 (komunikacja miejska).
- [ ] Potwierdzić z prowadzącym, że 21 tabel wystarczy; w przeciwnym razie dodać 3 zapasowe.
- [ ] Kto bierze moduły A, B i C?
- [ ] Potwierdzić proponowane widoki, procedury i wyzwalacze.
- [ ] Czy na punkty za GUI wystarczy strona internetowa, czy musi to być aplikacja desktopowa?
