# Sprint 3 Planning

## Sprint 3 Goal
Deliver advanced features including PDF export, Quick Planner with auto-scheduler, admin panel, available seats display, and accessibility improvements. Migrate database to Neon (cloud-hosted) and complete unit testing with CI pipeline.

---

## Sprint Details
- **Sprint Duration:** 03/24/2026 – 04/13/2026
- **Meetings:** 6 scrum meetings (03/24, 03/26, 03/31, 04/02, 04/07, 04/09)
- **Location:** In-person / Microsoft Teams

**Participants:**
- Jimin Lee (Scrum Master)
- Alyssa Mobley
- Zachary Lukas
- Nahyun Kim
- MD HR Rahman

---

## Sprint 3 User Stories & Tasks

### Unit Testing (Assignment 6)

> Each team member writes 10+ unit tests covering their implemented features.

**Tasks:**
- Write unit tests for course-related functions (Alyssa)
- Write unit tests for time parsing and formatting (Nahyun)
- Write unit tests for user/plan endpoints (Zachary)
- Write unit tests for password hashing and verification (Habib)
- Write unit tests for API endpoints (Jimin)
- Set up CI pipeline with GitHub Actions (Jimin)
- Reorganize test files into individual modules (Jimin)

---

### FR-10 — PDF Export
> As a student, I want to export my schedule as a PDF document.

**Tasks:**
- Implement PDF generation from schedule data (Alyssa)
- Fix PDF layout: prevent page split, improve styling (Jimin)

### FR-04 — Quick Planner (Auto-Scheduler)
> As a student, I want the system to automatically generate conflict-free schedule options.

**Tasks:**
- Build Quick Planner UI with save/load and regenerate (Jimin)
- Create schedule generator module with DB queries (Zachary)
- Implement conflict-free schedule combination algorithm (Zachary)
- Add Load Plan endpoint and logic (Zachary)

### FR-12 — Compare Plans
> As a student, I want to compare Plan A and Plan B side-by-side.

**Tasks:**
- Add side-by-side plan comparison modal in Quick Planner (Jimin)
- Improve compare modal time-label readability (Jimin)

### FR-09 — Admin Panel
> As an admin, I want to view student schedules and manage registrations.

**Tasks:**
- Include user role in auth lookup and login responses (Nahyun)
- Create admin router with student plan lookup endpoint (Nahyun)
- Build admin login flow and admin panel frontend (Jimin)

### FR-18 — Admin Override
> As an admin, I want to override registration restrictions for students.

**Tasks:**
- Add admin override endpoint (Habib)
- Refactor override to proper routes and schemas (Habib)

### FR-15 — Available Seats
> As a student, I want to see how many seats are available in each course section.

**Tasks:**
- Implement available seats functionality in frontend (Alyssa)
- Add seating information to course search results (Nahyun)
- Add seating info to plan load responses (Nahyun)

### FR-30 — Database Integration
> Connect remaining frontend features to the Neon PostgreSQL database.

**Tasks:**
- Migrate local DB to Neon cloud database (Nahyun)
- Implement FR-30 database integration (Jimin)
- Fix DB connection to use DATABASE_URL from .env (Jimin)
- Fix Vercel routing for API endpoints (Jimin)

### Search Improvements
- Fix search returning no results with combined inputs (Jimin)
- Add pagination to course search results — 10 per page (Jimin)
- Restore term dropdown and original placeholders (Jimin)

### Accessibility & UX
- Fix accessibility issues (Alyssa)
- Improve login input handling on mobile (Jimin)
- Correct weekly schedule course time block placement (Nahyun)
- Auto-load saved plan on login (Jimin)

---

## Sprint 3 Task Ownership

| Member | Issues / Tasks |
|--------|---------------|
| Jimin Lee | Quick Planner UI, Compare Plans, Admin Panel frontend, FR-30 DB integration, search fixes, pagination, auto-load plan, Vercel routing, mobile UX |
| Alyssa Mobley | PDF export (FR-10), Available Seats frontend, accessibility fixes |
| Zachary Lukas | Schedule Generator module, Load Plan endpoint, generator bug fixes |
| Nahyun Kim | Neon DB migration, seating info, admin endpoints, schedule data fixes, time format corrections |
| MD HR Rahman | Admin override endpoint (FR-18), refactoring |

---

## Branches Created
| Branch | Created | Owner |
|--------|---------|-------|
| `sprint3_issue#63_nahyunkim036` | 03/23 | Nahyun Kim |
| `sprint3_issue#10_alyssamoble2004` | 03/31 | Alyssa Mobley |
| `sprint3_issue#76_clicelee` | 04/02 | Jimin Lee |
| `sprint3_issue#79_clicelee` | 04/02 | Jimin Lee |
| `sprint3_issue#4_clicelee` | 04/05 | Jimin Lee |
| `sprint3_issue#9_clicelee` | 04/06 | Jimin Lee |
| `sprint3_issue#66_clicelee` | 04/06 | Jimin Lee |
| `sprint3_issue#65_nahyunkim036` | 04/06 | Nahyun Kim |
| `feature/fr18-overrides` | 04/07 | MD HR Rahman |
| `sprint3_issue#86_nahyunkim036` | 04/08 | Nahyun Kim |
| `sprint3_issue#8_ZacharyLukas` | 04/09 | Zachary Lukas |
| `sprint3_issue#87_ZacharyLukas` | 04/09 | Zachary Lukas |
| `sprint3_issue#85_alyssamoble2004` | 04/09 | Alyssa Mobley |
| `sprint3_issue#88_clicelee` | 04/09 | Jimin Lee |
| `sprint3_issue#16_alyssamoble2004` | 04/13 | Alyssa Mobley |
| `sprint3_issue#98_nahyunkim036` | 04/13 | Nahyun Kim |

---

## Sprint 3 Deliverables
- Unit tests for all modules with CI pipeline (Assignment 6)
- PDF export functionality
- Quick Planner with auto-scheduler and plan comparison
- Admin panel with role-based authentication and student schedule lookup
- Admin override endpoint (FR-18)
- Available seats display with real-time seating data
- Neon DB cloud migration
- Search pagination and bug fixes
- Accessibility improvements and mobile UX enhancements
- Full database integration (FR-30)

---

## Sprint 3 Success Criteria
- All features functional on deployed Vercel instance
- CI pipeline passing with all unit tests green
- Admin and student workflows both operational
- Schedule generation produces conflict-free plans
- PDF export generates clean, printable schedules
