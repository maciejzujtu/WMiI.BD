# Baza danych szkoły: zakres projektu

31 gru 2026 · @Maciej

## Temat “Baza danych szkoły”

Baza danych to elektroniczny dziennik liceum, można inspirować się aplikacją Vulcan.  Nauczyciele wpisują lekcje, obecności i oceny, a uczniowie widzą w jednym miejscu wszystko o swoim dniu w szkole.

**Dynamika bazy danych**

- **Uczniowie** widzą swoje oceny, plan lekcji, frekwencję, nadchodzące sprawdziany i zadania domowe, uwagi, ogłoszenia, zastępstwa i szczęśliwy numerek.
- **Nauczyciele** wpisują temat i obecność na każdej lekcji, wystawiają i poprawiają oceny, zapowiadają sprawdziany, zadają zadania domowe i wpisują uwagi.

#### Ograniczenia i założenia

- Jedno liceum,

* jeden rok szkolny, bez podziału klas na grupy (czyli nie przechowujemy poprzednich lat szkolnych itp.)
* &#32;Oceny to zwykła skala 1 do 6, tylko oceny bieżące,
* bez semestrów i ocen końcowych.
* Rodzice, wysyłanie wiadomości, opłaty i stołówka są poza zakresem.
* Wszystkie dane są wygenerowanymi danymi testowymi.

#### Ekrany

Aplikacja ma część dla ucznia, która jest głównym produktem, mały panel nauczyciela, który dostarcza jej dane.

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

## Baza danych: 24 tabele w trzech modułach

24 tabele dzielą się na trzy moduły po 8, po jednym na osobę.

- Moduł A to kto i co jest w szkole,
- Moduł B to kiedy i gdzie odbywają się lekcje,
- Moduł C to oceny i informacje, które dostaje uczeń.

| Moduł | Tabela | Co przechowuje |
| --- | --- | --- |
| A | person | Wspólne dane każdej osoby: imię, nazwisko, PESEL, e-mail, telefon |
| A | student | Dane tylko ucznia: klasa, numer w dzienniku |
| A | teacher | Dane tylko nauczyciela: tytuł, data zatrudnienia, klasa, której jest wychowawcą |
| A | user\_account | Login, skrót hasła, rola (uczeń lub nauczyciel) |
| A | class | Klasa, np. 2B, z profilem (mat-fiz, biol-chem) |
| A | subject | Przedmioty: matematyka, polski, angielski |
| A | classroom | Numer sali, piętro, liczba miejsc |
| A | day\_off | Dni wolne od zajęć: święta, ferie, dni dyrektorskie |
| B | teaching\_assignment | Kto uczy jakiego przedmiotu w jakiej klasie i ile godzin tygodniowo |
| B | lesson\_slot | Dzwonki: lekcja 1 to 8:00 do 8:45 itd. |
| B | timetable\_entry | Przydział w danym dniu tygodnia, na danej godzinie i w sali, z datami obowiązywania od i do |
| B | lesson | Lekcja, która się odbyła danego dnia, z tematem |
| B | attendance | Każdy uczeń na każdej lekcji: obecny, nieobecny, spóźniony lub usprawiedliwiony |
| B | substitution | Lekcja prowadzona przez innego nauczyciela, przeniesiona lub odwołana |
| B | lucky\_number | Szczęśliwy numerek na dany dzień |
| B | absence\_excuse | Usprawiedliwienie nieobecności: uczeń zgłasza, wychowawca zatwierdza lub odrzuca |
| C | grade\_type | Sprawdzian, kartkówka, odpowiedź ustna, zadanie domowe, aktywność |
| C | grade | Ocena ucznia od 1 do 6 z przedmiotu, z rodzajem, datą i nauczycielem |
| C | grade\_history | Wcześniejsza wartość oceny po poprawie, z datą i powodem |
| C | test | Sprawdzian zapowiedziany dla klasy: przedmiot, data, zakres |
| C | homework | Zadanie domowe dla klasy: przedmiot, data zadania, termin, opis |
| C | homework\_submission | Oddane zadanie domowe: uczeń, data oddania, czy w terminie |
| C | remark | Uwaga nauczyciela o uczniu, pozytywna lub negatywna |
| C | announcement | Ogłoszenie dla całej szkoły lub klasy, z datą publikacji |

## Wymagania kursu

Uzgodniony zakres spełnia wszystkie wymagania ze `CONTEXT.md` który jest przepisanym plikiem z kursu BD na Pegazie. Widoki, procedury i wyzwalacze poniżej to propozycje, a nie jakieś strict requirement tutaj.

| Wymaganie | Jak baza je spełnia |
| --- | --- |
| 8 tabel na osobę, co najmniej 10 w sumie | 24 tabele, 8 na osobę (patrz wyżej) |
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
2. Zmiana oceny zapisuje jej starą wartość w `grade_history`
3. Nauczyciel nie może mieć dwóch lekcji na tej samej godzinie
4. W sali nie mogą odbywać się dwie lekcje na tej samej godzinie
5. Klasa może mieć najwyżej 3 sprawdziany w tygodniu
6. Nauczyciel może wystawić ocenę tylko z przedmiotu, którego uczy w klasie danego ucznia

## Technologie

Baza działa na MySQL, aplikacja to strona internetowa w Pythonie, a całość uruchamia się jednym poleceniem przez Docker Compose.

| Element | Wybór | Status |
| --- | --- | --- |
| Silnik bazy | MySQL, proponowana wersja 9.7 LTS (8.4 LTS też zadziała) | Zdecydowane: MySQL; wersja do potwierdzenia |
| Język aplikacji | Python | Zdecydowane |
| Rodzaj aplikacji | Strona internetowa | Zdecydowane |
| Framework i sterownik | Flask z szablonami HTML, sterownik PyMySQL | Propozycja |
| Środowisko | Docker Compose: kontener MySQL i kontener aplikacji, ten sam na każdym laptopie | Zdecydowane |
| Dane testowe | Skrypt w Pythonie generujący uczniów, oceny i lekcje | Propozycja |
| Sprawdzenie w GitHubie | Przy każdym pushu baza budowana od zera ze skryptów SQL | Propozycja |

Skrypty SQL leżą w osobnych folderach: tabele, widoki, procedury, wyzwalacze i dane testowe. MySQL nie pozwala wyzwalaczowi zmieniać tabeli, na której działa, ale żaden z zaproponowanych wyzwalaczy tego nie wymaga; błędy zgłaszają przez `SIGNAL`.
