# SPAS Course Registration and Scheduling System (CRSS)

CCS 3201 · Meru University of Science and Technology · Group 1
Java 17 · Spring Boot 3.3 · Spring Security · Spring Data JPA · Thymeleaf · PostgreSQL 16 · Flyway

## Run it

Requirements: JDK 17+, Maven 3.9+, Docker (for PostgreSQL).

```bash
docker compose up -d          # PostgreSQL on localhost:5432 (db/user/password: crss)
mvn spring-boot:run           # http://localhost:8080
mvn test                      # scheduling engine tests
```

In IntelliJ IDEA: open the folder as a Maven project and run `CrssApplication`.
To use another database, set `DB_URL`, `DB_USER`, `DB_PASSWORD`.

## Demo accounts (password for all: `Password@123`)

| Role | Number | Name |
|---|---|---|
| CoD | `MUST/STAFF/0081` | Prof. Daniel Mutua |
| Lecturer | `MUST/STAFF/0102` | Dr. Grace Wanjiru |
| Lecturer | `MUST/STAFF/0117`, `MUST/STAFF/0125` | Mr. Peter Kimathi, Dr. Amina Hassan |
| Student | `SC205/114077/23` | Michelle Nasidai |
| Student | `SC205/111849/23`, `SC205/114063/23` | Simon Mbithi, Daniel Nzioki |
| Student | `SC205/114051/23` | Richard Maina (has NOT completed SCS 2202, so SCS 3304 is rejected: prerequisite demo) |

Demo data (set `crss.demo-data=false` to disable) loads 8 courses, 6 rooms and a generated, published timetable.
New sign-ups need the e-mail code. With `crss.show-verification-code=true` the code is shown on screen and in the log.
CoD sign-up needs the invitation code `MUST-COD-2026` (`crss.cod-invite-code`).

## Suggested demo script (maps to the three SRS scenarios)

1. **Register for Course**: sign in as Michelle, Course registration, register for SCS 3301. Then sign in as Richard and try SCS 3304: rejected for the missing prerequisite. Try two courses at the same time: rejected for the clash.
2. **CoD approval**: sign in as the CoD, Registrations, approve or reject with a note.
3. **Generate Class Schedule**: CoD, Schedule builder, Generate schedule. Use "Add a class manually" to create a clash on purpose; a conflict card appears with a suggested fix, "Apply suggested fixes" resolves it, and "Publish" is blocked until no conflicts remain.
4. **View Weekly Timetable**: sign in as a student, Weekly timetable (pending approvals are tagged).
5. **Lecturer**: sign in as Dr. Grace, My courses, View students. Trying another lecturer's course URL returns 403 (SR-10.3).

## Requirements traceability

| SRS | Where implemented |
|---|---|
| SR-01 Login, role-based access | `SecurityConfig`, `AuthController`, `UserService`; role chooser, role-mismatch page, account verification |
| SR-02 View courses | `StudentController.courseList`, `student/courses.html` |
| SR-03 Registration (+DR-01, 04, 05, 06) | `RegistrationService.register`: semester, duplicate, seats (row-locked), prerequisites, credit load, clash |
| SR-04 Weekly timetable | `TimetableService`, `student/timetable.html` |
| SR-05 Add/edit courses | `CourseService.save`, `cod/course-form.html` |
| SR-06 Assign lecturers | `CourseService.assignLecturer` (warns about overlaps) |
| SR-07 Generate schedules (+DR-02, 03, 07) | `scheduling/ScheduleSolver` (backtracking), `ConflictDetector`, `ScheduleService` |
| SR-08 Enrolment | `cod/registrations.html`, `RegistrationService.decide` |
| SR-09/10 Lecturer views | `LecturerController` (ownership check -> 403) |
| UR-C-05 Enrolment report | `ReportService`, `cod/reports.html` |
| NFR-03/08 Security, privacy | BCrypt, CSRF on every form, session timeout, role rules, 15-minute verification codes |
| NFR-04 Reliability | PostgreSQL transactions; unique constraint on (student, course, semester) |
| NFR-05/06 Portability, modularity | Java 17, Docker Compose, layered packages |

## Design decisions to confirm with your lecturer

* **Registration = automatic checks, then CoD approval** (your choice). Seats are reserved while a request is Pending and released if it is rejected or withdrawn.
* **Credit load** min 12 / max 24 (`application.properties`) is a placeholder for DR-05. Confirm the real values.
* **Teaching week**: Mon-Fri, four 2-hour periods (09-11, 11-13, 14-16, 16-18). Edit `Slots.java` to change it.
* **Student clashes** are prevented at cohort level (same programme + year) when generating, and per student at registration time.
* **Not implemented** (marked "proposed" in your SRS): University Records System and Notification Service integrations. `UserService.issueCode` is where an email sender would plug in.

## Project layout

```
src/main/java/com/meru/crss
  config/      CrssProperties, SecurityConfig
  domain/      JPA entities + enums
  repo/        Spring Data repositories
  scheduling/  Pure-Java engine (no Spring): ScheduleSolver, ConflictDetector, Slots
  service/     RegistrationService, ScheduleService, CourseService, TimetableService, ReportService, UserService, DemoDataSeeder
  web/         Auth, Student, Lecturer, CoD controllers
src/main/resources
  db/migration/V1__schema.sql   PostgreSQL schema (Flyway)
  templates/ static/            Thymeleaf pages, CSS (Figma tokens, light/dark), JS
```
