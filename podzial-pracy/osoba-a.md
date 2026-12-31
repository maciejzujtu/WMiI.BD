# Osoba A: ludzie i struktura szkoły

Moduł A to kto i co jest w szkole. Inne moduły wskazują na te tabele, więc A zaczyna pierwsza. Tabel jest tu najmniej, dlatego A dodatkowo przygotowuje wspólną infrastrukturę projektu. Kolumny i klucze są w [SCHEMA.md](https://claude.ai/artifact/22gBbnWh87nCXtAy2u5CAF).

## Tabele (8)

1. person
2. teacher
3. class
4. student
5. user_account
6. subject
7. classroom
8. day_off

## Widoki i funkcje (2)

- Wolne sale na danej godzinie lekcyjnej
- Strona główna ucznia: dzisiejsze lekcje, nowe oceny, szczęśliwy numerek, ogłoszenia

## Procedury (1)

- Dodanie ucznia: rekordy w person, student i user_account naraz

## Wspólna infrastruktura

- Foldery w repo: `sql/a`, `sql/b`, `sql/c` i `app/`
- Docker Compose: kontener MySQL i kontener aplikacji, uruchamiane jednym poleceniem
- Skrypt, który buduje bazę od zera we właściwej kolejności
- Sprawdzenie w GitHubie: przy każdym pushu baza budowana od zera ze skryptów SQL
- Szkielet aplikacji we Flasku: układ strony, menu i połączenie z bazą
- Logowanie ucznia i nauczyciela
- Kopie zapasowe: skrypt kopii i opis strategii (pełna co tydzień, różnicowa codziennie, 30 dni, test odtworzenia co miesiąc)

## Ekrany

- Logowanie
- Lista klas i lista uczniów w klasie

## Dane testowe

- Kilka klas, nauczyciele, około 25 uczniów na klasę, przedmioty, sale i dni wolne

## Lista zadań

- [ ] Foldery w repo i Docker Compose
- [ ] Tabele modułu A w `sql/a`
- [ ] Push tabel A, żeby B i C mogli ruszyć
- [ ] Sprawdzenie w GitHubie
- [ ] Szkielet Flaska i logowanie
- [ ] Dane testowe modułu A
- [ ] Widoki i procedura
- [ ] Ekrany modułu A
- [ ] Kopie zapasowe
