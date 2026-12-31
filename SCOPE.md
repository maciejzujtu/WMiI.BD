# Baza danych szkoły: zakres projektu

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

Aplikacja ma część dla ucznia, która jest głównym produktem, i część dla nauczyciela podobnie jak na stronie e-dziennika.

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

Lista tabel z powiązaniami znajduje się w [SCHEMA.md](SCHEMA.md).

## Wymagania kursu

Uzgodniony zakres spełnia wszystkie wymagania z `CONTEXT.md` który jest przepisanym plikiem z kursu BD na Pegazie. Widoki, procedury i wyzwalacze poniżej to propozycje, a nie jakieś strict requirement tutaj.

| Wymaganie | Jak baza je spełnia |
| --- | --- |
| 8 tabel na osobę, co najmniej 10 w sumie | 24 tabele, 8 na osobę |
| Atrybuty zmieniające się w czasie | `timetable_entry` z datami obowiązywania od i do; `grade_history` przechowuje wcześniejsze wartości ocen |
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

1. Dodanie ucznia: rekordy w person, student i user_account naraz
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

## Tech Stack

Baza działa na MySQL, aplikacja to strona internetowa w Pythonie, a całość uruchamia się jednym poleceniem przez Docker Compose.

| Element | Wybór |
| --- | --- |
| Silnik bazy | MySQL |
| Język aplikacji | Python |
| Rodzaj aplikacji | Strona internetowa |
| Framework i sterownik | Flask z szablonami HTML, sterownik PyMySQL |
| Środowisko | Docker Compose: kontener MySQL i kontener aplikacji, ten sam na każdym laptopie |
| Dane testowe | Skrypt w Pythonie generujący uczniów, oceny i lekcje |
| Sprawdzenie w GitHubie | Przy każdym pushu baza budowana od zera ze skryptów SQL |

Skrypty SQL leżą w osobnych folderach: tabele, widoki, procedury, wyzwalacze i dane testowe. MySQL nie pozwala wyzwalaczowi zmieniać tabeli, na której działa, ale żaden z zaproponowanych wyzwalaczy tego nie wymaga; błędy zgłaszają przez `SIGNAL`.
