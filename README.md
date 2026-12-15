# IntelliClass — University Timetable Scheduler

An automated university timetable scheduling system built with **Spring Boot**, **React**, and **Timefold Solver**. Instead of spending days manually cross-checking teacher availability, room capacities, and overlapping classes in spreadsheets, IntelliClass models the scheduling problem as a constraint-satisfaction task and instantly generates conflict-free schedules, while still letting admins drag, swap, edit, and export timetables to PDF.

---

## Screenshots

### 1. Landing Page & Overview
![Landing Page](docs/screenshots/home.jpg)
*Overview of the platform, scheduling workflow, and built-in constraint guide.*

### 2. University Setup (Departments, Majors, Rooms & Periods)
![University Configuration](docs/screenshots/university-setup.png)
*Managing academic departments, majors, classroom capacities/types, and daily class periods.*

### 3. Teacher Management & Weekly Availability
![Teacher Management-1](docs/screenshots/teacher-1.png)
*Managing lecturers*

![Teacher Management-2](docs/screenshots/teacher-2.png)
*Registering lecturers and uploading profile photos*

![Teacher Management-3](docs/screenshots/teacher-3.png)
*Adding Contact Information*

![Teacher Management-4](docs/screenshots/teacher-4.png)
*Assigning qualified subjects*

![Teacher Management-5](docs/screenshots/teacher-5.png)
*Setting unavailable time slots.*

### 4. Timetable Generator & Interactive Schedule Grid
![Timetable Grid](docs/screenshots/timetable-grid.png)
*AI-generated weekly schedule with live slot swapping, manual overrides, and conflict validation.*

### 5. Exported PDF Timetable
![PDF Export](docs/screenshots/pdf-export.png)
*Print-ready timetable formatted via Thymeleaf and OpenPDF.*

---

## Key Features

- **Automated Constraint-Based Scheduling:** Uses **Timefold Solver (v2.1.0)** to assign subjects, teachers, rooms, and class periods across the week without hard conflicts.
- **Full Academic Modeling:** Organizes Departments, Majors, Subjects, Rooms, Sessions (academic terms/batches), and configurable daily Class Periods.
- **Teacher Workload & Availability Tracking:** Lets admins define which subjects each teacher can teach and block out specific days/periods when a lecturer is unavailable.
- **Interactive Manual Adjustments:** After generating a timetable, admins can swap two slots or edit individual assignments directly in the UI—backed by `TimetableValidationService` so manual tweaks don't accidentally introduce room or teacher clashes.
- **One-Click PDF Export:** Renders clean, printable class schedules using Thymeleaf templates and Flying Saucer / OpenPDF.
- **Cloud Image Storage:** Integrates with Supabase Storage to host teacher profile photos.
- **Interactive API Docs:** Includes Swagger UI (`springdoc-openapi`) out of the box for testing endpoints.

---

## How the System Works

The application splits responsibilities cleanly between a **React (Vite)** frontend and a **Spring Boot** backend organized by domain:

1. **Academic Setup (`department`, `major`, `room`, `class_period`, `session`):** Admins configure the university's structure—rooms (lecture halls vs. labs), daily period slots, and active academic sessions.
2. **Faculty & Subjects (`teacher`, `subject`, `storage`):** Teachers are registered with their assigned subjects (`TeacherSubject`), profile photos (stored via `SupabaseStorageService`), and weekly availability matrices (`TeacherAvailability`).
3. **Solver Fact Mapping (`timetable/solver`):** When generation is triggered (`GenerationRequestDTO`), `TimetableFactory` converts database entities into lightweight solver facts (`RoomFact`, `TeacherFact`, `SubjectFact`, `SessionFact`, `TimeslotFact`) and initializes planning entities (`TimeSlot`) inside `TimetableSchedule`.
4. **Optimization (`TimefoldSolverService` & `TimetableConstraintProvider`):** Timefold evaluates candidate schedules against **Hard** and **Soft** constraints, minimizing penalties until it finds a feasible, well-balanced timetable.
5. **Post-Processing & Validation (`TimetableValidationService` & `PdfExportService`):** The solved schedule is persisted as `TimetableSlot` records. Any manual edits or swaps go through validation checks before saving, and finalized schedules can be exported to PDF.

---

## Scheduling Constraints (Hard vs. Soft)

Timefold scores every possible timetable using a `HardSoftScore`:
- **Hard Constraints** represent non-negotiable rules. A valid timetable must have **0 hard constraint violations** (a score of `0hard`).
- **Soft Constraints** represent quality-of-life preferences. Violations don't break the schedule, so the solver trades them off to find the cleanest overall layout.

> *(Paste `TimetableConstraintProvider.java` and `ConstraintExplanation.jsx` so I can replace this placeholder block with every exact rule, condition, and weight from your code!)*

### Hard Constraints (Must Not Be Violated)
- **No Teacher Double-Booking:** *[Details from `TimetableConstraintProvider` to be inserted]*
- **No Room Double-Booking:** *[Details from `TimetableConstraintProvider` to be inserted]*
- **No Student Group / Major Clash:** *[Details from `TimetableConstraintProvider` to be inserted]*
- **Teacher Availability Respect:** *[Details from `TimetableConstraintProvider` to be inserted]*
- **Room Type / Capacity Matching:** *[Details from `TimetableConstraintProvider` to be inserted]*

### Soft Constraints (Optimized for Schedule Quality)
- **Workload & Gap Distribution:** *[Details from `TimetableConstraintProvider` to be inserted]*
- **Consecutive Lecture / Lab Rules:** *[Details from `TimetableConstraintProvider` to be inserted]*

### Manual Swap & Edit Validation (`TimetableValidationService`)
When an admin manually swaps two slots (`TimetableSlotSwapRequestDTO`) or updates a single slot (`TimetableSlotUpdateRequestDTO`) after the solver finishes, the backend re-checks:
- *[Exact validation rules from `TimetableValidationService.java` to be inserted]*

---

## 🛠️ Tech Stack

### Backend
- **Java 25** & **Spring Boot 4.1.0** (Spring WebMVC, Spring Data JPA)
- **Timefold Solver 2.1.0** (Constraint satisfaction & optimization engine)
- **MySQL** (Relational persistence)
- **MapStruct 1.5.5** (Entity-to-DTO mapping)
- **Thymeleaf + Flying Saucer OpenPDF 9.1.22** (HTML-to-PDF timetable generation)
- **Springdoc OpenAPI 3.0.2** (Swagger API documentation)
- **Supabase Storage** (Teacher profile image hosting)

### Frontend
- **React** with **Vite**
- **Custom CSS** (Modular component styling)
- **Fetch / `apiClient.js`** (REST API integration)

---

## Project Structure

```text
timetable-scheduler/
├── src/main/java/com/uni_project/timetable_scheduler/
│   ├── class_period/        # Daily period definitions (start/end times)
│   ├── department/          # Academic departments
│   ├── major/               # Degree majors / student cohorts
│   ├── room/                # Classrooms and labs
│   ├── session/             # Academic terms / sessions
│   ├── subject/             # Courses and credit/period requirements
│   ├── teacher/             # Lecturers, subject mappings, search specifications
│   ├── storage/             # Supabase cloud storage integration
│   ├── timetable/
│   │   ├── controllers/     # Timetable generation, CRUD, swap & availability endpoints
│   │   ├── entities/        # TimetableSlot & TeacherAvailability JPA entities
│   │   ├── service/         # Solver orchestration, manual edit validation, PDF export
│   │   └── solver/          # Timefold PlanningEntity, PlanningSolution, Facts & Constraints
│   ├── exception/           # Global exception handling & entity-in-use guards
│   └── web_config/          # CORS & web configuration
├── src/main/resources/
│   ├── application.properties
│   └── templates/
│       └── timetable-pdf-template.html
├── frontend/
│   └── src/
│       ├── components/      # Layout, ConstraintExplanation, landing sections
│       ├── utils/           # API client helper
│       ├── TimeTableMain.*  # Interactive schedule viewer, generator & slot editor
│       ├── UniversityMain.* # Department, major, room & period management
│       ├── TeacherList.*    # Faculty directory & availability management
│       └── TeacherRegistration.* / TeacherEditForm.jsx
├── Dockerfile
├── docker-compose.yaml
└── pom.xml
