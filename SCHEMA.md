# Kontrakt schematu bazy danych szkoły

To jedyne źródło prawdy o nazwach tabel, kolumn i kluczy. Każdy pisze `CREATE TABLE` dla swojego modułu według tego pliku. Zmiana czegokolwiek tutaj wymaga zgody właściciela tabeli i aktualizacji tego pliku w tym samym commicie.

Silnik: MySQL (InnoDB, `utf8mb4`). Status: **szkic do uwag**.

## Konwencje

- Nazwy tabel i kolumn: `snake_case`, po angielsku, tabele w liczbie pojedynczej (`student`, nie `students`).
- Klucz główny: `id INT AUTO_INCREMENT`. Wyjątek: `student` i `teacher` mają klucz `person_id` (dziedziczenie).
- Klucz obcy: `<tabela>_id`, np. `class_id`. Kolumny wskazujące na nauczyciela nazywają się `teacher_id` (lub z przedrostkiem, np. `substitute_teacher_id`) i wskazują na `teacher.person_id`.
- Daty: `DATE`, momenty w czasie: `DATETIME`, godziny: `TIME`.
- `NN` = `NOT NULL`, `UQ` = `UNIQUE`.

## Kolejność tworzenia

Skrypty uruchamiają się zawsze w kolejności **A → B → C**. Moduły B i C zależą tylko od A, a nie od siebie nawzajem.

1. A: `person`, `teacher`, `class`, `student`, `user_account`, `subject`, `classroom`, `day_off`
2. B: `lesson_slot`, `teaching_assignment`, `timetable_entry`, `lesson`, `attendance`, `substitution`, `lucky_number`, `absence_excuse`
3. C: `grade_type`, `grade`, `grade_history`, `test`, `homework`, `homework_submission`, `remark`, `announcement`

## Diagram powiązań

```mermaid
flowchart LR
    subgraph A["Moduł A: osoby i struktura"]
        person["person"]
        teacher["teacher"]
        student["student"]
        user_account["user_account"]
        cls["class"]
        subject["subject"]
        classroom["classroom"]
        day_off["day_off"]
    end
    subgraph B["Moduł B: plan i lekcje"]
        lesson_slot["lesson_slot"]
        teaching_assignment["teaching_assignment"]
        timetable_entry["timetable_entry"]
        lesson["lesson"]
        attendance["attendance"]
        substitution["substitution"]
        lucky_number["lucky_number"]
        absence_excuse["absence_excuse"]
    end
    subgraph C["Moduł C: oceny i informacje"]
        grade_type["grade_type"]
        grade["grade"]
        grade_history["grade_history"]
        test["test"]
        homework["homework"]
        homework_submission["homework_submission"]
        remark["remark"]
        announcement["announcement"]
    end

    teacher --> person
    student --> person
    user_account --> person
    student --> cls
    cls -->|wychowawca| teacher

    teaching_assignment --> teacher
    teaching_assignment --> cls
    teaching_assignment --> subject
    timetable_entry --> teaching_assignment
    timetable_entry --> lesson_slot
    timetable_entry --> classroom
    lesson --> timetable_entry
    attendance --> lesson
    attendance --> student
    substitution --> timetable_entry
    absence_excuse --> student

    grade --> student
    grade --> subject
    grade --> grade_type
    grade_history --> grade
    test --> cls
    homework --> cls
    homework_submission --> homework
    homework_submission --> student
    remark --> student
    announcement --> cls
```

Strzałka `X --> Y` znaczy, że tabela X ma klucz obcy wskazujący na Y. Dla czytelności pominięto część strzałek do `teacher` i `subject`; pełna lista kluczy jest w tabelach poniżej.

## Moduł A: osoby i struktura szkoły

### person
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| first_name | VARCHAR(50) | NN |
| last_name | VARCHAR(80) | NN |
| pesel | CHAR(11) | NN, UQ |
| email | VARCHAR(120) | UQ |
| phone | VARCHAR(20) | |
| birth_date | DATE | NN |

### teacher (dziecko `person`)
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| person_id | INT | PK, FK → person.id |
| title | VARCHAR(30) | np. „mgr”, „dr” |
| hire_date | DATE | NN |

### class
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| name | VARCHAR(5) | NN, UQ, np. „2B” |
| year_level | TINYINT | NN, CHECK 1–4 |
| profile | VARCHAR(50) | np. „mat-fiz” |
| homeroom_teacher_id | INT | UQ, FK → teacher.person_id, może być NULL |

Strzałka idzie tylko z klasy do wychowawcy. `teacher` nie ma kolumny z klasą, żeby tabele nie wskazywały na siebie nawzajem.

### student (dziecko `person`)
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| person_id | INT | PK, FK → person.id |
| class_id | INT | NN, FK → class.id |
| register_number | TINYINT | NN; UQ razem z `class_id` |

### user_account
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| person_id | INT | NN, UQ, FK → person.id |
| login | VARCHAR(50) | NN, UQ |
| password_hash | VARCHAR(255) | NN |
| role | ENUM('student','teacher') | NN |
| created_at | DATETIME | NN, domyślnie teraz |

### subject
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| name | VARCHAR(60) | NN, UQ |
| short_name | VARCHAR(10) | NN, UQ |

### classroom
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| number | VARCHAR(10) | NN, UQ |
| floor | TINYINT | NN |
| seats | SMALLINT | NN, CHECK > 0 |

### day_off
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| date_from | DATE | NN |
| date_to | DATE | NN, CHECK date_to ≥ date_from |
| reason | VARCHAR(100) | NN, np. „ferie zimowe” |

## Moduł B: plan i lekcje

### lesson_slot
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| slot_number | TINYINT | NN, UQ |
| start_time | TIME | NN |
| end_time | TIME | NN, CHECK end_time > start_time |

### teaching_assignment
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| teacher_id | INT | NN, FK → teacher.person_id |
| class_id | INT | NN, FK → class.id |
| subject_id | INT | NN, FK → subject.id |
| hours_per_week | TINYINT | NN, CHECK > 0 |

UQ (`class_id`, `subject_id`): bez grup jeden przedmiot w klasie ma jednego nauczyciela.

### timetable_entry (dane zmienne w czasie)
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| teaching_assignment_id | INT | NN, FK → teaching_assignment.id |
| weekday | TINYINT | NN, CHECK 1–5 (poniedziałek–piątek) |
| lesson_slot_id | INT | NN, FK → lesson_slot.id |
| classroom_id | INT | NN, FK → classroom.id |
| valid_from | DATE | NN |
| valid_to | DATE | NULL = obowiązuje nadal |

### lesson
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| timetable_entry_id | INT | NN, FK → timetable_entry.id |
| lesson_date | DATE | NN; UQ razem z `timetable_entry_id` |
| teacher_id | INT | NN, FK → teacher.person_id (kto faktycznie prowadził) |
| topic | VARCHAR(255) | NN |

### attendance
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| lesson_id | INT | NN, FK → lesson.id |
| student_id | INT | NN, FK → student.person_id |
| status | ENUM('present','absent','late','excused') | NN, domyślnie 'present' |

UQ (`lesson_id`, `student_id`).

### substitution
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| timetable_entry_id | INT | NN, FK → timetable_entry.id |
| substitution_date | DATE | NN; UQ razem z `timetable_entry_id` |
| kind | ENUM('substitute','moved','cancelled') | NN |
| substitute_teacher_id | INT | FK → teacher.person_id, NULL gdy odwołana |
| new_classroom_id | INT | FK → classroom.id, może być NULL |
| note | VARCHAR(255) | |

### lucky_number
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| day | DATE | NN, UQ |
| number | TINYINT | NN, CHECK 1–40 |

### absence_excuse
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| student_id | INT | NN, FK → student.person_id |
| date_from | DATE | NN |
| date_to | DATE | NN, CHECK date_to ≥ date_from |
| reason | VARCHAR(255) | NN |
| status | ENUM('pending','accepted','rejected') | NN, domyślnie 'pending' |
| reviewed_by_teacher_id | INT | FK → teacher.person_id, NULL do rozpatrzenia |
| submitted_at | DATETIME | NN |

## Moduł C: oceny i informacje

Moduł C wskazuje tylko na tabele z A. Wyjątek: wyzwalacz „nauczyciel ocenia tylko swój przedmiot” czyta `teaching_assignment` z B, ale to etap 3, kiedy wszystkie tabele już istnieją.

### grade_type
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| name | VARCHAR(40) | NN, UQ, np. „sprawdzian” |

### grade
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| student_id | INT | NN, FK → student.person_id |
| subject_id | INT | NN, FK → subject.id |
| teacher_id | INT | NN, FK → teacher.person_id |
| grade_type_id | INT | NN, FK → grade_type.id |
| value | TINYINT | NN, CHECK 1–6 |
| issued_on | DATE | NN |
| description | VARCHAR(255) | |

### grade_history (dane zmienne w czasie)
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| grade_id | INT | NN, FK → grade.id, ON DELETE CASCADE |
| old_value | TINYINT | NN |
| new_value | TINYINT | NN |
| changed_at | DATETIME | NN |
| reason | VARCHAR(255) | np. „poprawa sprawdzianu” |

### test
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| class_id | INT | NN, FK → class.id |
| subject_id | INT | NN, FK → subject.id |
| teacher_id | INT | NN, FK → teacher.person_id |
| test_date | DATE | NN |
| scope | VARCHAR(255) | NN |
| announced_on | DATE | NN |

### homework
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| class_id | INT | NN, FK → class.id |
| subject_id | INT | NN, FK → subject.id |
| teacher_id | INT | NN, FK → teacher.person_id |
| assigned_on | DATE | NN |
| due_on | DATE | NN, CHECK due_on ≥ assigned_on |
| description | TEXT | NN |

### homework_submission
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| homework_id | INT | NN, FK → homework.id |
| student_id | INT | NN, FK → student.person_id |
| submitted_at | DATETIME | NN |

UQ (`homework_id`, `student_id`).

### remark
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| student_id | INT | NN, FK → student.person_id |
| teacher_id | INT | NN, FK → teacher.person_id |
| kind | ENUM('positive','negative') | NN |
| content | VARCHAR(500) | NN |
| created_at | DATETIME | NN |

### announcement
| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| teacher_id | INT | NN, FK → teacher.person_id (autor) |
| class_id | INT | FK → class.id, NULL = cała szkoła |
| title | VARCHAR(150) | NN |
| content | TEXT | NN |
| published_at | DATETIME | NN |

## Jak zmieniać ten plik

1. Chcesz zmienić cudzą tabelę: napisz do właściciela (issue na GitHubie albo czat).
2. Właściciel zmienia tabelę i ten plik w jednym commicie.
3. Zmiana, która psuje czyjś klucz obcy, wychodzi w checku na GitHubie, zanim trafi do wszystkich.
