# Podział pracy

Każda osoba ma jeden moduł: 8 tabel, ich dane testowe, widoki, procedury, wyzwalacze i ekrany, które je pokazują.

| Osoba | Moduł | Tabele | Widoki | Procedury | Wyzwalacze | Dodatkowo |
|---|---|---|---|---|---|---|
| [A](osoba-a.md) | Ludzie i struktura szkoły | 1–8 | 2 | 1 | 0 | Docker, sprawdzenie w GitHubie, szkielet Flaska, logowanie, kopie zapasowe |
| [B](osoba-b.md) | Plan lekcji i lekcje | 9–16 | 4 | 3 | 2 | |
| [C](osoba-c.md) | Oceny i informacje | 17–24 | 4 | 1 | 3 | Dziennik ocen (GUI za 6 pkt) |
| Razem | | 24 | 10 | 5 | 5 | |

## Kolejność

1. A pushuje tabele modułu A. B i C w tym czasie piszą swoje tabele według SCHEMA.md.
2. Baza buduje się tak: wszystkie tabele (A, potem B, potem C), potem widoki, procedury, wyzwalacze i na końcu dane testowe. Dzięki temu widok może korzystać z tabel innego modułu.
3. Każdy robi swoje ekrany na szkielecie Flaska od A.

## Zasady

- Tabelę zmienia tylko jej właściciel. Zmiana kolumny to najpierw zmiana w SCHEMA.md.
- Każdy pushuje tylko do swojego folderu `sql/a`, `sql/b` lub `sql/c`.
- Z 6 proponowanych procedur pominięto wprowadzanie nowego wpisu w planie. Z 6 wyzwalaczy pominięto sprawdzanie zakresu oceny 1–6, bo robi to już CHECK w tabeli.
