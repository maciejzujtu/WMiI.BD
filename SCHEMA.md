# Kontrakt schematu bazy danych szkoły

## Konwencje

- Każda tabela ma klucz główny `id`, nadawany automatycznie.
- Wyjątek: `student` i `teacher` mają klucz `person_id`, bo dziedziczą po `person`.
- Klucz obcy nazywa się jak tabela, na którą wskazuje, np. `class_id`.
- Klucz obcy do nauczyciela to `teacher_id` i wskazuje na `teacher.person_id`.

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

- Strzałka z X do Y znaczy, że tabela X ma klucz obcy wskazujący na Y.
- Dla czytelności pominięto część strzałek do teacher i subject.

## Moduł A

### 1. person

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| first_name | VARCHAR(50) | NOT NULL |
| last_name | VARCHAR(80) | NOT NULL |
| pesel | CHAR(11) | NOT NULL, UNIQUE |
| email | VARCHAR(120) | UNIQUE |
| phone | VARCHAR(20) |  |
| birth_date | DATE | NOT NULL |

### 2. teacher (dziecko person)

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| person_id | INT | PK, FK → person.id |
| title | VARCHAR(30) | np. „mgr”, „dr” |
| hire_date | DATE | NOT NULL |

### 3. class

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| name | VARCHAR(5) | NOT NULL, UNIQUE, np. „2B” |
| year_level | TINYINT | NOT NULL, CHECK 1–4 |
| profile | VARCHAR(50) | np. „mat-fiz” |
| homeroom_teacher_id | INT | UNIQUE, FK → teacher.person_id, może być NULL |

Strzałka idzie tylko z klasy do wychowawcy. `teacher` nie ma kolumny z klasą, żeby tabele nie wskazywały na siebie nawzajem.

### 4. student (dziecko person)

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| person_id | INT | PK, FK → person.id |
| class_id | INT | NOT NULL, FK → class.id |
| register_number | TINYINT | NOT NULL; UNIQUE razem z class_id |

### 5. user_account

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| person_id | INT | NOT NULL, UNIQUE, FK → person.id |
| login | VARCHAR(50) | NOT NULL, UNIQUE |
| password_hash | VARCHAR(255) | NOT NULL |
| role | ENUM(‘student’,’teacher’) | NOT NULL |
| created_at | DATETIME | NOT NULL, domyślnie teraz |

### 6. subject

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| name | VARCHAR(60) | NOT NULL, UNIQUE |
| short_name | VARCHAR(10) | NOT NULL, UNIQUE |

### 7. classroom

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| number | VARCHAR(10) | NOT NULL, UNIQUE |
| floor | TINYINT | NOT NULL |
| seats | SMALLINT | NOT NULL, CHECK > 0 |

### 8. day_off

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| date_from | DATE | NOT NULL |
| date_to | DATE | NOT NULL, CHECK date_to ≥ date_from |
| reason | VARCHAR(100) | NOT NULL, np. „ferie zimowe” |

## Moduł B

### 9. lesson_slot

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| slot_number | TINYINT | NOT NULL, UNIQUE |
| start_time | TIME | NOT NULL |
| end_time | TIME | NOT NULL, CHECK end_time > start_time |

### 10. teaching_assignment

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| teacher_id | INT | NOT NULL, FK → teacher.person_id |
| class_id | INT | NOT NULL, FK → class.id |
| subject_id | INT | NOT NULL, FK → subject.id |
| hours_per_week | TINYINT | NOT NULL, CHECK > 0 |

UNIQUE (class_id, subject_id): bez grup jeden przedmiot w klasie ma jednego nauczyciela.

### 11. timetable_entry (dane zmienne w czasie)

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| teaching_assignment_id | INT | NOT NULL, FK → teaching_assignment.id |
| weekday | TINYINT | NOT NULL, CHECK 1–5 (poniedziałek–piątek) |
| lesson_slot_id | INT | NOT NULL, FK → lesson_slot.id |
| classroom_id | INT | NOT NULL, FK → classroom.id |
| valid_from | DATE | NOT NULL |
| valid_to | DATE | NULL = obowiązuje nadal |

### 12. lesson

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| timetable_entry_id | INT | NOT NULL, FK → timetable_entry.id |
| lesson_date | DATE | NOT NULL; UNIQUE razem z timetable_entry_id |
| teacher_id | INT | NOT NULL, FK → teacher.person_id (kto faktycznie prowadził) |
| topic | VARCHAR(255) | NOT NULL |

### 13. attendance

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| lesson_id | INT | NOT NULL, FK → lesson.id |
| student_id | INT | NOT NULL, FK → student.person_id |
| status | ENUM(‘present’,’absent’,’late’,’excused’) | NOT NULL, domyślnie ‘present’ |

UNIQUE (lesson_id, student_id).

### 14. substitution

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| timetable_entry_id | INT | NOT NULL, FK → timetable_entry.id |
| substitution_date | DATE | NOT NULL; UNIQUE razem z timetable_entry_id |
| kind | ENUM(‘substitute’,’moved’,’cancelled’) | NOT NULL |
| substitute_teacher_id | INT | FK → teacher.person_id, NULL gdy odwołana |
| new_classroom_id | INT | FK → classroom.id, może być NULL |
| note | VARCHAR(255) |  |

### 15. lucky_number

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| day | DATE | NOT NULL, UNIQUE |
| number | TINYINT | NOT NULL, CHECK 1–40 |

### 16. absence_excuse

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| student_id | INT | NOT NULL, FK → student.person_id |
| date_from | DATE | NOT NULL |
| date_to | DATE | NOT NULL, CHECK date_to ≥ date_from |
| reason | VARCHAR(255) | NOT NULL |
| status | ENUM(‘pending’,’accepted’,’rejected’) | NOT NULL, domyślnie ‘pending’ |
| reviewed_by_teacher_id | INT | FK → teacher.person_id, NULL do rozpatrzenia |
| submitted_at | DATETIME | NOT NULL |

## Moduł C

### 17. grade_type

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| name | VARCHAR(40) | NOT NULL, UNIQUE, np. „sprawdzian” |

### 18. grade

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| student_id | INT | NOT NULL, FK → student.person_id |
| subject_id | INT | NOT NULL, FK → subject.id |
| teacher_id | INT | NOT NULL, FK → teacher.person_id |
| grade_type_id | INT | NOT NULL, FK → grade_type.id |
| value | TINYINT | NOT NULL, CHECK 1–6 |
| issued_on | DATE | NOT NULL |
| description | VARCHAR(255) |  |

### 19. grade_history (dane zmienne w czasie)

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| grade_id | INT | NOT NULL, FK → grade.id, ON DELETE CASCADE |
| old_value | TINYINT | NOT NULL |
| new_value | TINYINT | NOT NULL |
| changed_at | DATETIME | NOT NULL |
| reason | VARCHAR(255) | np. „poprawa sprawdzianu” |

### 20. test

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| class_id | INT | NOT NULL, FK → class.id |
| subject_id | INT | NOT NULL, FK → subject.id |
| teacher_id | INT | NOT NULL, FK → teacher.person_id |
| test_date | DATE | NOT NULL |
| scope | VARCHAR(255) | NOT NULL |
| announced_on | DATE | NOT NULL |

### 21. homework

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| class_id | INT | NOT NULL, FK → class.id |
| subject_id | INT | NOT NULL, FK → subject.id |
| teacher_id | INT | NOT NULL, FK → teacher.person_id |
| assigned_on | DATE | NOT NULL |
| due_on | DATE | NOT NULL, CHECK due_on ≥ assigned_on |
| description | TEXT | NOT NULL |

### 22. homework_submission

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| homework_id | INT | NOT NULL, FK → homework.id |
| student_id | INT | NOT NULL, FK → student.person_id |
| submitted_at | DATETIME | NOT NULL |

UNIQUE (homework_id, student_id).

### 23. remark

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| student_id | INT | NOT NULL, FK → student.person_id |
| teacher_id | INT | NOT NULL, FK → teacher.person_id |
| kind | ENUM(‘positive’,’negative’) | NOT NULL |
| content | VARCHAR(500) | NOT NULL |
| created_at | DATETIME | NOT NULL |

### 24. announcement

| Kolumna | Typ | Uwagi |
| --- | --- | --- |
| id | INT | PK |
| teacher_id | INT | NOT NULL, FK → teacher.person_id (autor) |
| class_id | INT | FK → class.id, NULL = cała szkoła |
| title | VARCHAR(150) | NOT NULL |
| content | TEXT | NOT NULL |
| published_at | DATETIME | NOT NULL |

## 
