# AttendX — College Attendance Management System

## Project Information

| Item | Details |
|---|---|
| Project Number | P04 |
| Project Title | College Attendance Management System |
| Project Name | AttendX |
| Language | Java 17+ |
| Application Type | Menu-driven console application |
| Team Size | 3 members |
| Final Submission | 30 December 2026 |
| Presentation / Demo | 5 January 2027 |

## 1. Pain Point Solved

Colleges need to record attendance for many students across courses, sections and class sessions. Manual registers or separate spreadsheets can make it difficult to maintain consistent records, calculate current attendance accurately and identify students below the required threshold.

Common pain points include:
- Time-consuming manual attendance calculations.
- Duplicate or missing entries that can make records inaccurate.
- Students not knowing their current attendance standing.
- Time-consuming identification of defaulters.
- Repeated manual work to prepare course-wise reports.
- Inconsistent treatment of late attendance.

AttendX addresses these issues by providing a centralised application to record session-wise attendance, apply a configurable policy, calculate attendance percentages and identify students below the configured threshold.

## 2. Project Description

AttendX is a Java-based College Attendance Management System. It allows users to manage students, courses and sections, create class sessions, and record each student's attendance as **Present**, **Absent** or **Late**.

The system calculates attendance percentages for each student in a course. Late attendance can be counted as full or partial attendance according to a configurable policy. The default defaulter threshold is 75%, and the threshold can be configured.

The application prevents a student from receiving more than one attendance record for the same session. It lists students below the configured threshold and exports course-wise attendance reports to CSV. Records are persisted in files and loaded when the application restarts.

### Main Features

1. Student, course and section management.
2. Creation of dated class sessions.
3. Session-wise attendance marking.
4. Present, Absent and Late statuses.
5. Duplicate attendance prevention.
6. Configurable late-attendance weight and eligibility threshold.
7. Student-wise and course-wise attendance calculation.
8. Defaulter identification.
9. CSV attendance report generation.
10. File-based persistence.
11. Input validation and meaningful error messages.

### Optional Enhancements

- Calculate how many consecutive classes a student must attend to reach the eligibility threshold.
- Student attendance summary.
- Monthly attendance summaries.

Enhancements will be attempted after the mandatory requirements work correctly.

## 3. Team Members

| S. No. | Name | Roll Number | Role |
|---:|---|---|---|
| 1 | K. Vamsi Krishna | 2500031227 | Team Lead |
| 2 | G. Tharun | 2500030359 | Team Member |
| 3 | M. Dhanesh Sai Vardhan | 2500031191 | Team Member |

## 4. Responsibilities

Responsibilities are divided by modules so each member owns a clear part of the implementation. Integration, testing, code reviews and presentation preparation are shared responsibilities.

### K. Vamsi Krishna — Team Lead and Core Integration

- Coordinate the project and maintain the GitHub repository, issues and pull requests.
- Design and maintain the overall application structure and domain model.
- Implement the application entry point and console menu integration.
- Own class-session management and session validation.
- Ensure duplicate attendance in the same session is prevented.
- Integrate modules developed by teammates.
- Review pull requests and coordinate integration testing.
- Lead preparation of the architecture/UML explanation and presentation.

### G. Tharun — Student, Course and Section Management

- Implement adding, viewing, updating, searching and validating student records.
- Implement course and section management.
- Define and validate relationships between students, courses and sections.
- Implement the relevant repository/file persistence operations in coordination with the team.
- Prepare and execute test scenarios for student, course and section operations.
- Document and explain this module during the presentation.

### M. Dhanesh Sai Vardhan — Attendance Analytics and Reports

- Implement attendance percentage calculations.
- Implement configurable weighting for Present, Absent and Late statuses.
- Identify defaulters using the configured threshold.
- Implement course-wise CSV report generation.
- Implement the attendance recovery calculator as an enhancement, if time permits.
- Test calculation accuracy and report contents.
- Document and explain this module during the presentation.

### Shared Responsibilities

- Agree on domain classes, IDs, method signatures and data-file formats before parallel implementation.
- Each member works on separate feature branches and makes small, meaningful commits.
- Each member opens pull requests and reviews teammates' work before merge.
- All members test the integrated application and understand the complete system.
- Each member must explain their own contribution and the relevant OOP concepts.

## 5. Deliverables

### Software Deliverables

- Java 17+ source code organised into packages under `src/`.
- Menu-driven console application implementing all mandatory requirements.
- File-based persistence so records remain available after restarting the application.
- CSV export for course attendance reports.
- Input validation and custom exception handling for invalid operations.

### GitHub Repository Deliverables

- Shared team repository maintained by the team lead.
- `README.md` with project details, members and compile/run instructions.
- `.gitignore` for Java and IDE-generated files.
- Source code under `src/`.
- Sample input/data files under `data/`, where applicable.
- UML class diagram at `docs/uml.png`.
- Project report at `docs/report.pdf`.
- Presentation slides at `docs/slides.pdf`.
- Optional 3–5 minute demonstration video link in the README.

The team will use feature branches and pull requests. The final working version will be merged into `main` and tagged `v1.0` before the submission deadline.

## 6. Technology Stack and Design Approach

### Application and Development Technologies

| Area | Technology / Choice | Purpose |
|---|---|---|
| Programming language | Java 17+ | Core application |
| User interface | Java console (menu-driven) | User interaction; no separate web frontend in the initial scope |
| Collections | `List`, `Set`, `Map` | Store and organise domain records |
| Functional features | Streams and lambda expressions | Filtering defaulters and generating summaries |
| Enumerations | Java `enum` | Attendance statuses |
| File handling | Java I/O / NIO (`java.io`, `java.nio.file`) | Persist records and generate CSV reports |
| Version control | Git and GitHub | Branches, commits, reviews and collaboration |
| IDE | IntelliJ IDEA / Eclipse / VS Code | Java development |

### Database

The initial implementation will **not use an external database**. The project requirements call for persistence through files and Java standard libraries. AttendX will therefore use file-based storage. MySQL or PostgreSQL may be considered only if the instructor permits it and the team has sufficient time; they are not part of the initial scope.

### Proposed Design Patterns

| Pattern | Planned Use | Reason |
|---|---|---|
| Repository | Student, Course and Attendance repository interfaces with file-based implementations | Separate persistence from business logic |
| Strategy | Attendance weighting policy for Late status | Support alternative late-attendance rules without changing the calculator |
| Factory (where useful) | Create/select report exporters if multiple formats are introduced | Centralise object creation when there is a real need |

Patterns will be used only where they solve a design problem; unnecessary pattern usage will be avoided.

### SOLID Principles

- **Single Responsibility Principle:** Separate student management, session management, attendance calculation, persistence and report generation.
- **Open/Closed Principle:** Allow attendance policies or report formats to be extended through abstractions without rewriting core calculation logic.
- **Liskov Substitution Principle:** Repository and policy implementations must honour the contracts expected by their callers.
- **Interface Segregation Principle:** Keep interfaces focused, such as separate student, course and attendance repository interfaces.
- **Dependency Inversion Principle:** Business services should depend on repository and policy abstractions, not directly on file-handling classes.

## 7. Proposed Project Architecture

AttendX will follow a layered architecture. The console interface receives user input and calls application services. Services enforce business rules and use repository interfaces to access stored data. File-based repository implementations handle reading and writing records.

```text
                  +---------------------------+
                  |         Console UI        |
                  | Menus / Input / Messages  |
                  +-------------+-------------+
                                |
                                v
                  +---------------------------+
                  |    Application Services   |
                  | Student / Course /        |
                  | Session / Attendance /    |
                  | Report Services           |
                  +-------------+-------------+
                                |
                                v
                  +---------------------------+
                  |       Domain Model         |
                  | Student, Faculty, Course, |
                  | Section, ClassSession,     |
                  | AttendanceRecord, Policy  |
                  +-------------+-------------+
                                |
                                v
                  +---------------------------+
                  |    Repository Interfaces  |
                  | Student / Course /        |
                  | Attendance Repositories   |
                  +-------------+-------------+
                                |
                                v
                  +---------------------------+
                  |   File Repository Classes|
                  | Read / Write / Persist    |
                  +-------------+-------------+
                                |
                                v
                  +---------------------------+
                  |        Data Files         |
                  | Students / Courses /      |
                  | Sessions / Attendance     |
                  +---------------------------+

                  Report Service
                         |
                         v
                    CSV Reports
```

### Proposed Package Structure

```text
src/
└── attendx/
    ├── app/
    │   └── AttendXApplication.java
    ├── ui/
    │   └── ConsoleMenu.java
    ├── model/
    │   ├── Person.java
    │   ├── Student.java
    │   ├── Faculty.java
    │   ├── Course.java
    │   ├── Section.java
    │   ├── ClassSession.java
    │   ├── AttendanceRecord.java
    │   └── AttendanceStatus.java
    ├── policy/
    │   ├── AttendancePolicy.java
    │   └── LateAttendanceStrategy.java
    ├── service/
    │   ├── StudentService.java
    │   ├── CourseService.java
    │   ├── SessionService.java
    │   ├── AttendanceService.java
    │   ├── AttendanceCalculator.java
    │   └── ReportService.java
    ├── repository/
    │   ├── StudentRepository.java
    │   ├── CourseRepository.java
    │   ├── AttendanceRepository.java
    │   └── file/
    │       ├── FileStudentRepository.java
    │       ├── FileCourseRepository.java
    │       └── FileAttendanceRepository.java
    └── exception/
        ├── DuplicateAttendanceException.java
        └── InvalidAttendanceException.java

data/
docs/
test/
```

This structure is a proposal. Class names and package boundaries may change during implementation. The final UML diagram and report must match the actual code.

### Core Domain Rules

- A student must have a valid unique identifier.
- A course and section must exist before attendance is recorded for them.
- A class session must belong to a valid course/section and have a valid date.
- A student must not have more than one attendance record for the same session.
- Attendance status must be one of `PRESENT`, `ABSENT` or `LATE`.
- Attendance percentage must follow the configured late-attendance policy.
- Defaulter status is determined using the configured threshold (default: 75%).

### Attendance Calculation

Let:
- `P` = number of Present records.
- `A` = number of Absent records.
- `L` = number of Late records.
- `w` = configured weight for a Late record (`1.0` for full credit or `0.5` for half credit).

```text
Attendance Percentage =
((P + (w * L)) / (P + A + L)) * 100
```

The application must handle the case where no sessions have been recorded rather than dividing by zero.

## 8. Implementation and Quality Plan

1. Agree on domain classes, IDs, method signatures and data-file formats.
2. Build and test the domain model and validation rules.
3. Implement student, course and section management.
4. Implement session creation and attendance marking.
5. Implement attendance calculations and defaulter identification.
6. Implement file persistence and CSV export.
7. Integrate all modules through the console menu.
8. Test normal cases, invalid inputs, duplicate records and application restart.
9. Update the UML diagram to match the final code.
10. Complete the README, report, slides and fresh-clone demonstration.

### Testing Scenarios

- Add a valid student and reject a duplicate student ID.
- Create a valid course, section and session.
- Reject attendance for an unknown student or invalid session.
- Reject a second attendance entry for the same student and session.
- Verify attendance percentages for Present, Absent and Late under both late policies.
- Verify defaulter filtering at the configured threshold.
- Export a CSV and check its headings and records.
- Restart the application and verify that saved records are loaded.
- Enter invalid menu choices and malformed data; display an error and continue safely.

## 9. Project Evaluation Alignment

| Evaluation criterion | How the team will address it |
|---|---|
| Functionality — 40 marks | Demonstrate every mandatory requirement and handle invalid input |
| Code Quality — 20 marks | Apply OOP, encapsulation, SOLID, focused classes, meaningful names and reviewed pull requests |
| Innovation — 10 marks | Prioritise useful enhancements such as the attendance recovery calculator |
| Documentation — 15 marks | Maintain a complete README, accurate UML, report, slides and meaningful commit history |
| Presentation / Demo — 15 marks | Demonstrate from a fresh clone; ensure all three members explain their contributions |

## 10. GitHub Collaboration

- The team lead maintains the shared repository and adds the two teammates and instructor as collaborators.
- Each member clones the repository once and works in the shared local project.
- Create a separate branch for each feature or fix.
- Commit small, working changes with clear messages.
- Push the feature branch and open a pull request targeting `main`.
- A teammate reviews the pull request before it is merged.
- Do not push directly to `main`.
- Do not commit compiled `.class` files, IDE folders, credentials or unnecessary archives.
- Merge the final working version and create the `v1.0` tag for submission.

## 11. Conclusion

AttendX aims to make college attendance recording and monitoring more accurate, consistent and efficient. By combining Java object-oriented design, collections, streams, enums, validation and file handling, the project will provide a maintainable attendance-management application while demonstrating the design and implementation principles covered in Advanced Object-Oriented Programming.

---

**Document status:** Initial project proposal. Update this document as implementation decisions are finalised so that it remains consistent with the delivered application.
