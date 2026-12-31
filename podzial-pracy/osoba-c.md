# Osoba C: oceny i informacje dla ucznia

Moduł C to oceny i informacje, które dostaje uczeń. Tabele C wskazują tylko na tabele A, nie na B. Kolumny i klucze są w [SCHEMA.md](https://claude.ai/artifact/22gBbnWh87nCXtAy2u5CAF).

## Tabele (8)

17. grade_type
18. grade
19. grade_history (dane zmienne w czasie: stare wartości ocen)
20. test
21. homework
22. homework_submission
23. remark
24. announcement

## Widoki i funkcje (4)

- Oceny ucznia z każdego przedmiotu ze średnią
- Funkcja: średnia ucznia z przedmiotu
- Średnie klas z każdego przedmiotu
- Nadchodzące sprawdziany i zadania domowe klasy

## Procedury (1)

- Dodanie lub poprawienie oceny z zapisem starej wartości w historii

## Wyzwalacze (3)

- Zmiana oceny zapisuje jej starą wartość w grade_history
- Klasa może mieć najwyżej 3 sprawdziany w tygodniu
- Nauczyciel może wystawić ocenę tylko z przedmiotu, którego uczy w klasie danego ucznia

## Ekrany

- Uczeń: oceny, sprawdziany, zadania domowe, uwagi, ogłoszenia
- Nauczyciel: dziennik ocen z dodawaniem, edycją, usuwaniem i przeglądaniem ocen (to jest GUI za dodatkowe 6 pkt)

## Dane testowe

- Rodzaje ocen, oceny z całego roku z kilkoma poprawami, sprawdziany, zadania, uwagi i ogłoszenia

## Lista zadań

- [ ] Tabele modułu C w `sql/c` (można pisać od razu według SCHEMA.md)
- [ ] Dane testowe modułu C
- [ ] Wyzwalacze
- [ ] Procedura
- [ ] Widoki i funkcja
- [ ] Ekrany modułu C, w tym dziennik ocen
