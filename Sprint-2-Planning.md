# Sprint 2 Planning

## Sprint 2 Goal
Integrate design patterns into the codebase, build the real database backend, implement the weekly schedule visualization with conflict detection, and establish save/load plan functionality.

---

## Sprint Details
- **Sprint Duration:** 02/19/2026 – 03/12/2026
- **Meetings:** 6 scrum meetings (02/24, 02/26, 03/03, 03/05, 03/10, 03/12)
- **Location:** In-person / Microsoft Teams

**Participants:**
- Jimin Lee (Scrum Master)
- Alyssa Mobley
- Zachary Lukas
- Nahyun Kim
- MD HR Rahman

---

## Sprint 2 User Stories & Tasks

### Design Patterns (Assignment 4)

#### Observer Pattern — Course Schedule Management
> When a student adds or removes a course, all dependent UI components (WeeklySchedule, MySchedule, credit counter) update automatically.

**Tasks:**
- Implement observer notification for course add/remove events (Jimin)
- Create MySchedule component with course list and Remove buttons (Jimin)
- Create WeeklySchedule calendar grid visualization (Jimin)

#### Facade Pattern — Course Details
> Simplify the interface for retrieving and displaying course details data.

**Tasks:**
- Apply Facade pattern to CourseDetails component (Alyssa)

#### Builder Pattern — Query Builder
> Construct complex SQL queries flexibly for course search operations.

**Tasks:**
- Implement QueryBuilder with method chaining for SQL construction (Zachary)

#### Strategy Pattern — Time Slot Parser
> Allow interchangeable parsing strategies for different time slot formats.

**Tasks:**
- Refactor time_slot_parser to use Strategy pattern (Nahyun)

#### Singleton Pattern — Auth Service
> Ensure a single shared instance of the authentication service.

**Tasks:**
- Implement AuthService as Singleton (Habib)

---

### FR-06 — Course Details Modal
> As a student, I want to click on a course to see its full details in a modal popup.

**Tasks:**
- Build Course Details modal component (Alyssa)
- Fix modal scrollbar clipping in Edge browser (Jimin)

### FR-07 — Error Handling
> As a student, I want to see clear error messages when something goes wrong.

**Tasks:**
- Create error message pop-up component (Alyssa)
- Add exceeding 18-credit error warning (Alyssa)

### FR-08 — Conflict Detection
> As a student, I want the system to highlight time conflicts when I add courses.

**Tasks:**
- Implement conflict detection algorithm (Jimin)
- Highlight conflicting time blocks in the weekly schedule (Jimin)

### FR-11 — Save / Load Plan
> As a student, I want to save my schedule plan and load it later.

**Tasks:**
- Create save plan endpoint with SQL queries (Zachary)
- Create load plan endpoint (Zachary, Nahyun)
- Implement plan save service layer (Nahyun)
- Add save plan button to MySchedule component (Jimin)
- Implement save plan POST handler in frontend (Jimin)

### Database Integration
> Migrate from mock data to real PostgreSQL database with proper authentication.

**Tasks:**
- Create backend folder structure (Nahyun)
- Add courses router with DB queries (Nahyun)
- Implement login API with bcrypt password hashing (Habib)
- Add meeting days, time, location to course search results (Nahyun)
- Configure Vercel deployment for React + FastAPI monorepo (Jimin)
- Integrate frontend login with FastAPI backend (Jimin)

---

## Sprint 2 Task Ownership

| Member | Issues / Tasks |
|--------|---------------|
| Jimin Lee | Observer pattern, WeeklySchedule, MySchedule, FR-08, save plan frontend, Vercel config, login integration |
| Alyssa Mobley | Facade pattern, Course Details modal (FR-06), Error messages (FR-07), 18-credit warning, search UI |
| Zachary Lukas | Builder pattern, save/load plan endpoints, SQL queries |
| Nahyun Kim | Strategy pattern, backend structure, courses router, DB connection, plan service, auth migration |
| MD HR Rahman | Singleton pattern, login API with bcrypt, test accounts |

---

## Branches Created
| Branch | Created | Owner |
|--------|---------|-------|
| `sprint2_issue#7_alyssamoble2004` | 02/21 | Alyssa Mobley |
| `sprint2_issue#20_alyssamoble2004` | 02/23 | Alyssa Mobley |
| `sprint2_issue#43_alyssamoble2004` | 03/02 | Alyssa Mobley |
| `sprint2_issue#21_clicelee` | 03/05 | Jimin Lee |
| `sprint2_issue#49_ZacharyLukas` | 03/05 | Zachary Lukas |
| `sprint2_issue#45_clicelee` | 03/07 | Jimin Lee |
| `sprint2_issue#47_alyssamoble2004` | 03/07 | Alyssa Mobley |
| `sprint2_issue#48_nahyunkim036` | 03/08 | Nahyun Kim |
| `sprint2_issue#50_Habib` | 03/08 | MD HR Rahman |
| `sprint2_issue#22_clicelee` | 03/10 | Jimin Lee |
| `sprint2_issue#23_clicelee` | 03/10 | Jimin Lee |
| `sprint2_issue#56_ZacharyLukas` | 03/11 | Zachary Lukas |
| `sprint2_issue#56_nahyunkim036` | 03/11 | Nahyun Kim |
| `sprint2_issue21_clicelee` | 03/12 | Jimin Lee |
| `sprint2_issue#11_clicelee` | 03/12 | Jimin Lee |

---

## Sprint 2 Deliverables
- 5 design patterns implemented (Observer, Facade, Builder, Strategy, Singleton)
- Course Details modal and error handling pop-ups
- 18-credit limit warning
- WeeklySchedule timetable visualization
- Conflict detection with visual highlighting (FR-08)
- Save/Load plan functionality (frontend + backend)
- PostgreSQL database integration with courses, auth, and plans
- Login API with bcrypt password hashing
- Course search from database with meeting days, time, and location
- Vercel deployment for React + FastAPI monorepo
