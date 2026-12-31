# Osoba B: plan lekcji i lekcje

Moduł B to kiedy i gdzie odbywają się lekcje. Tabele B wskazują tylko na tabele A, nie na C. Kolumny i klucze są w [SCHEMA.md](https://claude.ai/artifact/22gBbnWh87nCXtAy2u5CAF).

## Tabele (8)

9. lesson_slot
10. teaching_assignment
11. timetable_entry (dane zmienne w czasie: obowiązuje od i do)
12. lesson
13. attendance
14. substitution
15. lucky_number
16. absence_excuse

## Widoki i funkcje (4)

- Plan lekcji klasy na dany tydzień z uwzględnionymi zastępstwami
- Plan lekcji nauczyciela na dany tydzień
- Procent obecności ucznia z każdego przedmiotu
- Uczniowie zagrożeni: średnia poniżej 2 lub obecność poniżej 50% z któregoś przedmiotu (korzysta też z ocen C)

## Procedury (3)

- Zapisanie lekcji z obecnością całej klasy domyślnie ustawioną na obecny, żeby nauczyciel zmieniał tylko wyjątki
- Przydzielenie zastępstwa
- Losowanie szczęśliwego numerka na dany dzień

## Wyzwalacze (2)

- Nauczyciel nie może mieć dwóch lekcji na tej samej godzinie
- W sali nie mogą odbywać się dwie lekcje na tej samej godzinie

## Ekrany

- Uczeń: plan lekcji, frekwencja, szczęśliwy numerek, usprawiedliwienia
- Nauczyciel: wpisanie lekcji z tematem i obecnością

## Dane testowe

- Godziny lekcyjne, przydziały nauczycieli do klas, plan na cały rok, lekcje z obecnością, kilka zastępstw

## Lista zadań

- [ ] Tabele modułu B w `sql/b` (można pisać od razu według SCHEMA.md)
- [ ] Dane testowe modułu B
- [ ] Wyzwalacze
- [ ] Procedury
- [ ] Widoki
- [ ] Ekrany modułu B
