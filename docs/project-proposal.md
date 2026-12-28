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

## 1. Problem and Pain Point

Colleges record attendance for many students across courses, sections and class sessions. Paper registers and disconnected spreadsheets make it harder to maintain consistent records, calculate attendance accurately, identify students below a required threshold and prepare reports.

AttendX addresses manual effort, calculation errors, duplicate entries, missing records and difficulty tracking student attendance. It provides one Java application to manage academic records, record attendance per session, apply a configurable policy, calculate percentages and export course reports.

## 2. Project Description and Scope

AttendX is a Java 17+ menu-driven console application. Faculty-facing menu operations allow the user to manage students, courses and sections, create dated class sessions, record Present/Absent/Late status and view attendance summaries. Records are stored in local data files; no web server or external database is required in the initial scope.

### Mandatory features
1. Add, view, search and validate student records.
2. Manage courses and sections and their relationships.
3. Create dated class sessions for a valid course/section.
4. Mark each enrolled student Present, Absent or Late for a session.
5. Reject a duplicate attendance record for the same student and session.
6. Calculate attendance percentage using the configured Late policy.
7. Identify defaulters using a configurable threshold (initial default: 75%).
8. Generate a course-wise CSV attendance report.
9. Persist records to files and reload them when the application starts.
10. Validate input and show meaningful errors without unexpectedly terminating the application.

### Optional enhancements
- Calculate the number of consecutive future classes a student must attend to reach the configured threshold.
- Show student attendance or monthly summaries.

Optional features will be attempted only after the mandatory workflow works and is tested.

### Scope clarifications
- Login/authentication, web/mobile interfaces and an external database are outside the initial scope.
- Threshold and Late weighting are policy settings, not hard-coded institutional rules.
- The initial demo threshold is 75%; it must remain configurable and can be changed if directed by the instructor.

## 3. Team Members

| S. No. | Name | Roll Number | Project Role |
|---:|---|---|---|
| 1 | K. Vamsi Krishna | 2500031227 | Team Lead; application integration and session/attendance workflow |
| 2 | G. Tharun | 2500030359 | Student, course and section management; related persistence |
| 3 | M. Dhanesh Sai Vardhan | 2500031191 | Attendance policy, calculations, defaulter analysis and reports |

## 4. Individual Ownership and Contribution Plan

The responsibilities below describe agreed implementation ownership, not a claim that every item is already complete. Actual contribution must be evidenced by each member's own commits, feature branch, pull request, review activity and working demonstration.

### K. Vamsi Krishna — Team Lead and Core Workflow

**Primary ownership**
- Maintain the repository, coordinate milestones and integrate reviewed pull requests.
- Agree and maintain the shared domain model, identifiers, package boundaries and service/repository contracts with teammates.
- Implement the application entry point and console menu navigation.
- Implement class-session creation and validation, including the course/section relationship and session date.
- Implement the attendance-marking workflow and enforce one attendance record per student per session through the attendance service/repository contract.
- Integrate the student/course/section, attendance and report modules and resolve integration issues.

**Evidence to show**
- Own commits and PR for application/menu integration and session workflow.
- Test/demo showing invalid session rejection and duplicate attendance prevention.
- Review comments and integration fixes on teammates' PRs.

### G. Tharun — Student, Course and Section Management

**Primary ownership**
- Implement student creation, listing, searching and validation, including unique student IDs.
- Implement course and section creation, listing, searching and validation.
- Enforce valid relationships between students, courses and sections, including checks needed before a student can be included in a session.
- Implement the student/course/section repository interfaces' file-backed implementations using the agreed data format.
- Add tests for duplicate IDs, missing records and invalid course/section relationships.

**Evidence to show**
- Own commits and PR for student, course and section modules and their file repositories.
- Test/demo showing valid operations and rejected invalid/duplicate records.
- Review comments on another member's PR.

### M. Dhanesh Sai Vardhan — Attendance Analytics and Reports

**Primary ownership**
- Implement attendance percentage calculations using the agreed attendance-record model.
- Implement an AttendancePolicy abstraction for Late weighting (full or half credit), so policy decisions are not hard-coded in the calculator.
- Implement student/course attendance summaries and defaulter filtering using the configured threshold.
- Implement course-wise CSV report generation and validate exported headings and rows.
- Implement the attendance recovery calculator only if mandatory calculation/report workflows are complete.
- Add tests for calculation accuracy, zero-session handling, threshold boundaries and CSV output.

**Evidence to show**
- Own commits and PR for policy/calculation, defaulter analysis and CSV reporting.
- Test/demo showing Present/Absent/Late calculations under both Late policies and correct defaulter results.
- Review comments on another member's PR.

### Shared responsibilities
- Agree on method signatures, ID formats, file formats and validation rules before parallel coding.
- Each member reviews at least one teammate PR and responds to review feedback.
- All members run the integrated application and test cross-module workflows.
- Keep the proposal, UML, README and report aligned with the final source code.
- Every member must explain the complete architecture as well as their own module.

## 5. Deliverables

### Software
- Java 17+ source code under src/, organised into packages.
- Menu-driven console application implementing mandatory features.
- File-based persistence and CSV course reports.
- Input validation and meaningful custom exception handling.
- Tests or a repeatable documented test checklist for core rules.

### Repository and documentation
- README.md with project overview, team, requirements and compile/run instructions.
- .gitignore for Java and IDE-generated files.
- src/ for source code and data/ for runtime/sample data where appropriate.
- docs/uml.png for the final class diagram.
- docs/report.pdf for the project report.
- docs/slides.pdf for presentation slides.
- Optional 3–5 minute demonstration video link in the README.

The UML, report and slides must describe the implemented design, not merely this proposal.

## 6. Technology Stack and Design Decisions

| Area | Choice | Purpose |
|---|---|---|
| Language/runtime | Java 17+ | Object-oriented application |
| Interface | Java console menus | User interaction within project scope |
| Collections | List, Set, Map | Ordered records, uniqueness checks and lookup by ID |
| Functional features | Streams and lambda expressions | Filtering and summaries where readable |
| Status representation | AttendanceStatus enum | Restrict status to PRESENT, ABSENT or LATE |
| Persistence | Java I/O / NIO | Read and write local data files |
| Report output | CSV with Java file APIs | Portable course attendance report |
| Version control | Git and GitHub | Feature branches, commits, pull requests and review |
| IDE | IntelliJ IDEA, Eclipse or VS Code | Development |

### Persistence choice

The initial version uses file-based persistence and Java standard libraries. No external database is required. Repository interfaces isolate services from file formats so storage could be replaced later if scope changes and the instructor approves.

Each repository owns its entity data. The team must agree on file format, encoding, delimiter/escaping rules and ID references before implementation. Writes must avoid leaving partially written record sets. Runtime data and generated CSV reports belong under data/ or a documented output directory, not mixed with Java source.

### Design patterns — use only where justified

| Pattern | Application in AttendX | Reason |
|---|---|---|
| Repository | StudentRepository, CourseRepository, AttendanceRepository and SessionRepository interfaces with file-backed implementations | Services depend on contracts rather than file I/O details |
| Strategy | AttendancePolicy interface with a concrete Late-weight policy | Supports full-credit or half-credit Late treatment without rewriting the calculator |
| Factory | Not required initially | Add only if multiple exporter implementations or creation variants genuinely exist |

### SOLID application
- **SRP:** Student management, session management, attendance calculation, persistence and CSV export have separate responsibilities.
- **OCP:** A new attendance policy can implement the policy interface without rewriting the calculation workflow.
- **LSP:** File repository implementations must satisfy their repository interface contracts.
- **ISP:** Keep repository and policy interfaces small and focused.
- **DIP:** Services depend on repository and policy abstractions; file classes are supplied through construction/wiring in the application layer.

## 7. Architecture and Domain Design

### 7.1 Layered architecture

The console UI handles menus, input and display. Application services coordinate use cases and enforce workflow rules. Domain objects represent core concepts and invariants. Repository interfaces define persistence contracts; file repository classes implement those contracts using Java I/O/NIO.

```text
+------------------------------------------------------+
| Console UI                                           |
| AttendXApplication / ConsoleMenu                     |
| Input, menus, messages and display                   |
+---------------------------+--------------------------+
                            | calls use cases
                            v
+------------------------------------------------------+
| Application / Service Layer                          |
| StudentService | CourseService | SessionService      |
| AttendanceService | AttendanceCalculator | ReportService
| Coordinates workflows and applies business rules     |
+---------------------------+--------------------------+
                            | uses
                            v
+------------------------------------------------------+
| Domain Model and Policy                              |
| Person (abstract) -> Student, Faculty                |
| Course, Section, ClassSession, AttendanceRecord      |
| AttendanceStatus (enum), AttendancePolicy (interface)|
+---------------------------+--------------------------+
                            | services depend on contracts
                            v
+------------------------------------------------------+
| Repository Interfaces                                |
| StudentRepository | CourseRepository                 |
| SessionRepository | AttendanceRepository             |
+---------------------------+--------------------------+
                            | implemented by
                            v
+------------------------------------------------------+
| File-backed Repository Implementations               |
| FileStudentRepository | FileCourseRepository         |
| FileSessionRepository | FileAttendanceRepository     |
+---------------------------+--------------------------+
                            | reads / writes
                            v
+------------------------------------------------------+
| Local data files                                     |
| students | courses/sections | sessions | attendance  |
+------------------------------------------------------+

ReportService -> CSV file output
```

This is a dependency view, not a claim that domain objects call repositories. Services use domain objects and repository interfaces; repository implementations handle storage. ReportService produces CSV output using attendance data obtained through the service/repository workflow.

### 7.2 Proposed package structure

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
    │   └── AttendancePolicy.java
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
    │   ├── SessionRepository.java
    │   ├── AttendanceRepository.java
    │   └── file/
    │       ├── FileStudentRepository.java
    │       ├── FileCourseRepository.java
    │       ├── FileSessionRepository.java
    │       └── FileAttendanceRepository.java
    └── exception/
        ├── DuplicateAttendanceException.java
        ├── DuplicateStudentException.java
        └── InvalidAttendanceException.java

data/
docs/
test/
```

This is the target structure for planning. If implementation uses different names or combines a small class, update the UML and proposal to match the code. Do not create empty classes only to match the diagram.

### 7.3 Core domain relationships and invariants

- Person is an abstract base type for common identity details; Student and Faculty extend it. Faculty is represented as the actor/owner associated with a session; a separate faculty-management feature is not in the initial scope.
- A Course is associated with one or more Section records. A Section identifies the student group for that course.
- A ClassSession belongs to a valid section and has a valid date. Its course is obtained through that section or stored consistently; do not maintain conflicting course/section references.
- An AttendanceRecord links one student to one class session and stores one AttendanceStatus.
- The unique attendance key is the pair (studentId, sessionId). The attendance service/repository rejects a second record for that pair.
- A student must be valid and belong to the session's section before attendance is recorded.
- Status must be PRESENT, ABSENT or LATE.
- Threshold and Late weight are policy configuration, not duplicated constants across services.
- A calculation with zero recorded sessions must return a clearly defined result (for example, 0.0 or “Not available”) and must never divide by zero. Use the same choice in UI and CSV output.

### 7.4 OOP requirements demonstrated

- **Abstract class:** Person defines shared identity data/behaviour for Student and Faculty.
- **Inheritance:** Student and Faculty extend Person.
- **Interface:** AttendancePolicy and repository interfaces define contracts.
- **Custom exceptions:** DuplicateAttendanceException and InvalidAttendanceException communicate rejected operations.
- **Collections:** Map for ID lookup, Set for uniqueness and List for ordered results where suitable.
- **Streams/lambdas:** used for readable filtering and summaries, not as a substitute for clear domain methods.

### 7.5 Attendance calculation rule

Let P = number of Present records, A = number of Absent records, L = number of Late records and w = configured Late weight (1.0 for full credit or 0.5 for half credit).

```text
Attendance Percentage = ((P + (w * L)) / (P + A + L)) * 100
```

The denominator is the number of attendance records for the relevant student and course/section. The calculator handles a zero denominator safely. The same policy is applied to student summaries, defaulter lists and CSV reports.

## 8. Implementation, Integration and Quality Plan

### 8.1 Build sequence
1. Confirm entity IDs, relationships, method contracts and file formats together.
2. Implement the domain model, enum, policy contract and custom exceptions.
3. Implement student, course and section services and repositories.
4. Implement session creation and validation.
5. Implement attendance marking and duplicate protection.
6. Implement policy-based calculation and defaulter filtering.
7. Implement CSV export and persistence/reload.
8. Connect services to the console menu and wire dependencies in the application entry point.
9. Run integrated tests, fix defects and verify restart behaviour.
10. Update UML, README, report and slides from the final source code.

### 8.2 Minimum test scenarios

| ID | Scenario | Expected result |
|---|---|---|
| T01 | Add a valid student | Student is stored and can be found |
| T02 | Add a student with an existing ID | Operation is rejected with a clear message |
| T03 | Create a course and section | Valid relationship is stored |
| T04 | Create a session for an unknown section | Operation is rejected |
| T05 | Mark attendance for a student not in the section | Operation is rejected |
| T06 | Mark the same student twice for one session | Second record is rejected |
| T07 | Calculate with Present and Absent records | Percentage matches the formula |
| T08 | Calculate with Late weight 1.0 and 0.5 | Each policy produces the expected percentage |
| T09 | Calculate with no attendance records | No division by zero; agreed empty result shown |
| T10 | Filter at the configured threshold | Students below threshold are listed; boundary is consistent |
| T11 | Export a course CSV | Header and rows match selected course data |
| T12 | Restart after saving data | Previously saved records are loaded |
| T13 | Enter invalid menu input or malformed data | Error is displayed and application continues safely |

### 8.3 Integration rules
- Agree on method signatures and data formats before separate modules are implemented.
- A module owner commits on their own feature branch and opens a pull request.
- The reviewer checks correctness, naming, validation, tests and architecture fit.
- Merge after review feedback is resolved and relevant tests pass.
- Do not let two members independently define competing versions of the same domain class or file format.
- Test the complete flow: create student/course/section -> create session -> mark attendance -> calculate summary -> export report -> restart and reload.

## 9. Evaluation Alignment

| Evaluation criterion | AttendX evidence |
|---|---|
| Functionality — 40 marks | Mandatory workflows, correct calculations, duplicate prevention, persistence and CSV export |
| Code Quality — 20 marks | Encapsulation, cohesive classes, clear contracts, justified SOLID/pattern use, validation and reviewed PRs |
| Innovation — 10 marks | Useful attendance recovery calculation or summary enhancement after core requirements |
| Documentation — 15 marks | README, UML matching the code, report, slides and contribution evidence |
| Presentation / Demo — 15 marks | End-to-end demo; each member explains their module and how it integrates with the architecture |

## 10. GitHub Workflow and Contribution Evidence

- Use one shared repository with main as the integration branch.
- Each member creates a feature branch for assigned work, commits their own changes and pushes that branch.
- Each member opens at least one meaningful pull request to main; another teammate reviews it before merge.
- Avoid direct pushes to main for project feature work.
- Use meaningful commit messages that describe the change.
- Keep compiled class files, IDE folders, credentials and unrelated archives out of the repository.
- The team lead coordinates final integration and creates the v1.0 release tag after the working version is verified.

### Contribution record

Maintain a factual contribution log in docs/contribution-log.md with:
- Member name and roll number.
- Feature/module owned.
- Commit links and dates.
- Pull request links, review status and reviewer.
- Tests or demo evidence supplied by the member.
- Shared integration/review work.

GitHub can evidence commits, PRs and reviews. A normal local git pull is not reliably represented as an individual contribution, so do not use pull counts as the main measure. Describe contributions from actual repository history and work completed; do not assign commits or PRs to a member who did not make them.

## 11. Conclusion

AttendX aims to make college attendance recording and monitoring more accurate, consistent and efficient. Its layered design separates console interaction, application workflows, domain rules and file persistence. The three-member module ownership gives each member a clear implementation area while shared contracts, pull-request reviews and integration tests keep the application coherent. The final submission will document the implementation that actually exists in the repository.

---

**Document status:** Revised architecture and contribution plan. This is a proposal/plan; update it if implementation decisions change, and verify every class, package, feature and contribution claim against the final code and GitHub history before submission.
