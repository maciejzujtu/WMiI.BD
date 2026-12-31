# School database: scope

Dec 31, 2026 · @Maciej

## Goal

The database is a liceum’s electronic register for one school year, in the style of the Vulcan app: teachers enter lessons, attendance and grades, and students see everything about their own school day in one place. This is course topic 2 as written (subjects, teachers, students and their grades, classes and lessons), so it needs only a reservation on Pegaz.

**Why the school needs it.** Every school has to know who is in which class, who teaches what and when, what happened in each lesson, and how each student is doing. Without one database a teacher can be booked into two rooms at once, a grade can go missing, and a retaken test can overwrite the first result with no trace. The database stores each fact once and enforces those rules itself.

**Who uses it:**

- **Students** see their grades, timetable, attendance, upcoming tests and homework, teachers’ notes, announcements, substitutions and the lucky number.
- **Teachers** record each lesson’s topic and attendance, enter and correct grades, announce tests, set homework and write notes.

**Assumptions and limits.** One liceum, one school year, no class groups. Grades are plain 1 to 6, running grades only, with no terms or final grades. Parents, messages, fees and the canteen are out of scope. All data is generated test data.

## Screens

The app has a student side, which is the main product, and a small teacher panel that feeds it.

| Screen | User | Data shown |
| --- | --- | --- |
| Home | Student | Today’s lessons, the lucky number, new grades, new announcements, today’s substitutions |
| Grades | Student | Grades per subject with type, date, teacher, and the plain average; a corrected grade shows its earlier value |
| Timetable | Student | The week’s lessons: time, subject, teacher, classroom, with changes from substitutions marked |
| Attendance | Student | Each lesson marked present, absent, late or excused, with the attendance share per subject |
| Tests and homework | Student | Upcoming tests and homework with subject, date and description |
| Notes | Student | Teachers’ notes, positive or negative, with date and teacher |
| Announcements | Student | School-wide or class announcements |
| My lessons | Teacher | Today’s lessons from their timetable and substitutions |
| Lesson | Teacher | Record the topic and mark attendance for the whole class |
| Grade book | Teacher | Add or correct a grade for a student in a subject they teach |
| Tests, homework, notes | Teacher | Announce a test, set homework, write a note |

The course GUI requirement (add, edit, delete and browse one table) fits the teacher’s grade book, or a simple student list.

## Database: 21 tables in three modules

The 21 tables split into three modules of 7, one per person. Module A is who and what the school has, module B is when and where lessons happen, and module C is what students get marked and told.

| Module | Table | Holds |
| --- | --- | --- |
| A. People and school structure | person | Shared fields for everyone: first name, surname, PESEL, email, phone |
| A | student | Student-only fields: class, number in the register |
| A | teacher | Teacher-only fields: academic title, hire date, homeroom class |
| A | user\_account | Login, password hash, role (student or teacher) |
| A | class | A class such as 2B, with its profile (mat-fiz, biol-chem) |
| A | subject | Subjects: maths, Polish, English |
| A | classroom | Room number, floor, number of seats |
| B. Timetable and lessons | teaching\_assignment | Who teaches which subject to which class, and hours per week |
| B | lesson\_slot | Bell times: lesson 1 is 8:00 to 8:45, and so on |
| B | timetable\_entry | A teaching assignment on a weekday, in a slot and a room, valid from and to |
| B | lesson | A lesson that took place on a date, with its topic |
| B | attendance | Each student at each lesson: present, absent, late or excused |
| B | substitution | A lesson taken by another teacher, moved or cancelled |
| B | lucky\_number | The day’s lucky number |
| C. Grades and notices | grade\_type | Test, quiz, oral answer, homework, activity |
| C | grade | A student’s grade from 1 to 6 in a subject, with type, date and teacher |
| C | grade\_history | The earlier value of a grade after a retake or correction, with date and reason |
| C | test | A test announced for a class: subject, date, scope |
| C | homework | Homework for a class: subject, set date, due date, description |
| C | remark | A teacher’s note about a student, positive or negative |
| C | announcement | A school-wide or class announcement with a publish date |

The course asks for 8 tables per person; the team settled on 21 for now and will confirm with the lab instructor. Three easy additions if needed: days off, absence excuses and homework submissions.

## Course requirements

The agreed scope covers every requirement except the table count. The views, procedures and triggers below are proposals, to be confirmed.

| Requirement | How the database meets it |
| --- | --- |
| 8 tables per person, at least 10 in total | 21 tables, 7 per person; 3 short of 24 (see above) |
| Attributes that change over time | timetable\_entry with valid from and to dates; grade\_history keeps a grade’s earlier values |
| Inheritance | person as the parent, with student and teacher as children, one table each |
| 10 views or functions | Listed below |
| 5 stored procedures | Listed below, 6 proposed |
| 5 triggers | Listed below, 6 proposed |
| Backup strategy | Weekly full backup, daily differential, 30 days kept, one test restore a month |
| GUI for one table (extra 6 points) | Teacher’s grade book: add, edit, delete and browse grades |

**Views and functions (proposed)**

1. A class’s timetable for a given week, with substitutions applied
2. A teacher’s timetable for a given week
3. A student’s grades per subject with the average
4. Function: a student’s average in a subject
5. Class averages per subject
6. Attendance share per student and subject
7. Students at risk: an average below 2 or attendance below 50% in any subject
8. Free classrooms in a given slot
9. Upcoming tests and homework for a class
10. A student’s home screen: today’s lessons, new grades, lucky number, announcements

**Stored procedures (proposed)**

1. Add a student, creating the person, student and account rows together
2. Record a lesson and mark the whole class present, so the teacher only changes the exceptions
3. Add or correct a grade, saving the old value to history
4. Assign a substitution
5. Draw the day’s lucky number
6. Publish a new timetable entry and close the old one

**Triggers (proposed)**

1. A grade must be from 1 to 6
2. Changing a grade writes its old value to grade\_history
3. A teacher cannot have two lessons in the same slot
4. A classroom cannot hold two lessons in the same slot
5. A class can have at most 3 tests a week
6. A teacher can grade only subjects they teach to that student’s class

## Open questions

- [ ] Reserve topic 2 on Pegaz; each topic goes to one group only. Backups: topic 4 (cinema) or topic 1 (transport).
- [ ] Confirm with the lab instructor that 21 tables is enough; otherwise add the 3 spares.
- [ ] Who owns modules A, B and C?
- [ ] Confirm the proposed views, procedures and triggers.
- [ ] Is a web page enough for the GUI points, or does it have to be a desktop app?
