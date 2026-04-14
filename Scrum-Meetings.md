# Scrum Meetings

Our team conducted scrum-style meetings twice a week (Tuesday and Thursday) throughout the project lifecycle. Each meeting lasted approximately 30–45 minutes, during which we reviewed progress, discussed blockers, and planned tasks for the next sprint period.

**Participants:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim, Habib Rahman

---

## Table of Contents
| # | Date | Phase |
|---|------|-------|
| 1 | [01/27/2026 (Tue)](#meeting-1--01272026-tue) | Pre-Sprint |
| 2 | [01/29/2026 (Thu)](#meeting-2--01292026-thu) | Pre-Sprint |
| 3 | [02/03/2026 (Tue)](#meeting-3--02032026-tue) | Pre-Sprint |
| 4 | [02/05/2026 (Thu)](#meeting-4--02052026-thu) | Pre-Sprint |
| 5 | [02/10/2026 (Tue)](#meeting-5--02102026-tue) | Sprint 1 |
| 6 | [02/12/2026 (Thu)](#meeting-6--02122026-thu) | Sprint 1 |
| 7 | [02/17/2026 (Tue)](#meeting-7--02172026-tue) | Sprint 1 |
| 8 | [02/19/2026 (Thu)](#meeting-8--02192026-thu) | Sprint 1 / Sprint 2 Kickoff |
| 9 | [02/24/2026 (Tue)](#meeting-9--02242026-tue) | Sprint 2 |
| 10 | [02/26/2026 (Thu)](#meeting-10--02262026-thu) | Sprint 2 |
| 11 | [03/03/2026 (Tue)](#meeting-11--03032026-tue) | Sprint 2 |
| 12 | [03/05/2026 (Thu)](#meeting-12--03052026-thu) | Sprint 2 |
| 13 | [03/10/2026 (Tue)](#meeting-13--03102026-tue) | Sprint 2 |
| 14 | [03/12/2026 (Thu)](#meeting-14--03122026-thu) | Sprint 2 Review |
| 15 | [03/24/2026 (Tue)](#meeting-15--03242026-tue) | Sprint 3 Kickoff |
| 16 | [03/26/2026 (Thu)](#meeting-16--03262026-thu) | Sprint 3 |
| 17 | [03/31/2026 (Tue)](#meeting-17--03312026-tue) | Sprint 3 |
| 18 | [04/02/2026 (Thu)](#meeting-18--04022026-thu) | Sprint 3 |
| 19 | [04/07/2026 (Tue)](#meeting-19--04072026-tue) | Sprint 3 |
| 20 | [04/09/2026 (Thu)](#meeting-20--04092026-thu) | Sprint 3 Review |

---

## Meeting 1 — 01/27/2026 (Tue)

**Phase:** Pre-Sprint  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim, Habib Rahman

### Review
- First team meeting — introductions and project kickoff.
- Discussed the project proposal document ("UniPlan: The Integrated Course Registration & Planning System").
- Reviewed the problem statement: Wayne State's Academica system forces students to browse courses and register in separate tabs, creating a frustrating workflow.

### Discussion
- Agreed on the project scope: a unified course registration dashboard with real-time schedule visualization.
- Identified target users: WSU students navigating the registration system.
- Began brainstorming core functional requirements (unified search, visual schedule, auto-planner).

### Plan for Next Meeting
- Finalize project proposal and submit.
- Set up the GitHub repository.
- Each member to research and propose technology stack preferences.

---

## Meeting 2 — 01/29/2026 (Thu)

**Phase:** Pre-Sprint  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim, Habib Rahman

### Review
- GitHub repository created with initial commit ([`8b80876`](https://github.com/WSU-4110/Uni-Plan/commit/8b80876) — first commit by Jimin Lee).


### Discussion
- Finalized the technology stack decision:
  - **Frontend:** React.js with Vite
  - **Backend:** FastAPI (Python)
  - **Database:** PostgreSQL
  - **Deployment:** Vercel
- Discussed the initial project proposal feedback and revision plan.

### Plan for Next Meeting
- Begin drafting the Software Requirements Specification (SRS) document.
- Define functional requirements (FR) and non-functional requirements (NR).
- Identify user stories for each feature.

---

## Meeting 3 — 02/03/2026 (Tue)

**Phase:** Pre-Sprint  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim, Habib Rahman

### Review
- Continued working on software requirements specification.
- No new commits — focus was on documentation and requirements gathering.

### Discussion
- Drafted initial list of functional requirements:
  - FR-01: Login / Authentication
  - FR-02: Course Search
  - FR-03: Course Filters (days, credits, instructor)
  - FR-04: Sort Search Results
  - FR-05: Responsive Design
  - FR-06: Course Details Modal
  - FR-07: Error Handling and Feedback
  - FR-08: Conflict Detection
- Discussed non-functional requirements (performance, accessibility, deployment).
- Assigned requirement sections to each team member for the SRS document.

### Plan for Next Meeting
- Complete and review the SRS document.
- Begin wireframe/mockup design for key pages.
- Prepare for Sprint 1 planning.

---

## Meeting 4 — 02/05/2026 (Thu)

**Phase:** Pre-Sprint  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review
- Fixed project name in README ([`577b1c7`](https://github.com/WSU-4110/Uni-Plan/commit/577b1c7)).
- SRS document in progress — team members contributed their assigned sections.

### Discussion
- Reviewed the SRS document draft collaboratively.
- Finalized the list of functional and non-functional requirements.
- Discussed the overall system architecture and component responsibilities.
- Agreed on project folder structure conventions.

### Plan for Next Meeting
- Submit the finalized SRS document.
- Create GitHub Issues for Sprint 1 tasks.
- Plan Sprint 1 backlog with task assignments.

---

## Meeting 5 — 02/10/2026 (Tue)

**Phase:** Sprint 1 Kickoff  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review
- SRS document completed and submitted.
- All team members reviewed the finalized requirements.

### Discussion
- **Sprint 1 Planning** — defined the sprint backlog:
  - Set up monorepo structure (pnpm workspace)
  - Initialize React project with Vite
  - Configure Vercel deployment
  - Implement Login Page UI
  - Build Course Search component
  - Create time slot parser
  - Set up PR template and branch naming convention
- Agreed on branch naming format: `sprint1_issue#<number>_<username>`

### Sprint 1 Task Assignment
| Member | Task |
|--------|------|
| Jimin Lee | Monorepo setup, Vite + React init, Vercel config, PR template |
| Alyssa Mobley | Login Page UI (FR-01) |
| Zachary Lukas | Time slot parser for course schedule data |
| Nahyun Kim | Time slot parser (Python backend) |
| Habib | Backend login/logout logic |

### Plan for Next Meeting
- Complete project scaffolding and initial deployment.
- Begin working on assigned Sprint 1 tasks.
- Each member to create their feature branch and start development.

---

## Meeting 6 — 02/12/2026 (Thu)

**Phase:** Sprint 1  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review — Completed Since Last Meeting (02/10 – 02/12)
- **Jimin Lee:**
  - Set up pnpm monorepo structure ([`89495e0`](https://github.com/WSU-4110/Uni-Plan/commit/89495e0))
  - Initialized React project with Vite ([`1e037dc`](https://github.com/WSU-4110/Uni-Plan/commit/1e037dc))
  - Configured Vercel deployment ([`6cf6cea`](https://github.com/WSU-4110/Uni-Plan/commit/6cf6cea))
  - Added PR template and .gitignore ([`4ac10e0`](https://github.com/WSU-4110/Uni-Plan/commit/4ac10e0), [`71ef6c9`](https://github.com/WSU-4110/Uni-Plan/commit/71ef6c9))
- **Alyssa Mobley:**
  - Started Login Page implementation ([`601c934`](https://github.com/WSU-4110/Uni-Plan/commit/601c934))
  - Finished base of Login Page ([`4634aeb`](https://github.com/WSU-4110/Uni-Plan/commit/4634aeb))
  - Added all text elements to Login Page ([`b5a6968`](https://github.com/WSU-4110/Uni-Plan/commit/b5a6968))

### Discussion
- Reviewed the deployed project on Vercel — confirmed baseline works.
- Discussed Login Page UI feedback: need to polish CSS styling and images.
- Zachary to start parser implementation for schedule data.

### Plan for Next Meeting
- Alyssa: Finish Login Page CSS polish and UI cleanup.
- Zachary: Complete time slot parser.
- Nahyun: Implement Python time_slot_parser.
- Jimin: Code review, fix bugs, image organization.
- Habib: Start backend login logic.

---

## Meeting 7 — 02/17/2026 (Tue)

**Phase:** Sprint 1  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review — Completed Since Last Meeting (02/12 – 02/17)
- **Zachary Lukas:**
  - Started and completed time slot parser ([`c74f96f`](https://github.com/WSU-4110/Uni-Plan/commit/c74f96f), [`2c7ee01`](https://github.com/WSU-4110/Uni-Plan/commit/2c7ee01))
- **Alyssa Mobley:**
  - Finished Login Page UI ([`d5e2368`](https://github.com/WSU-4110/Uni-Plan/commit/d5e2368))
  - Multiple CSS refinements ([`f2fe761`](https://github.com/WSU-4110/Uni-Plan/commit/f2fe761) – [`4572a62`](https://github.com/WSU-4110/Uni-Plan/commit/4572a62))
  - Finished CourseSearch component ([`edb7c8b`](https://github.com/WSU-4110/Uni-Plan/commit/edb7c8b), [`8d579d7`](https://github.com/WSU-4110/Uni-Plan/commit/8d579d7))
- **Nahyun Kim:**
  - Added Python time_slot parser ([`09c1af7`](https://github.com/WSU-4110/Uni-Plan/commit/09c1af7))
- **Jimin Lee:**
  - Relocated and renamed image files ([`94e9b83`](https://github.com/WSU-4110/Uni-Plan/commit/94e9b83))
  - Fixed nvm compatibility issues ([`98ce108`](https://github.com/WSU-4110/Uni-Plan/commit/98ce108))

### Discussion
- Reviewed Login Page UI — approved the final design.
- CourseSearch component working with mock data.
- Parser implementations (JS + Python) both complete — discussed integration plan.
- Need to add React Router for page navigation, course filtering, and responsive design.

### Plan for Next Meeting
- Jimin: Add React Router, implement course filters (FR-03), sort (FR-04), Tailwind CSS styling.
- Habib: Start backend login/logout endpoints.
- Alyssa: UI refinements and heading text fixes.
- All: Prepare for Sprint 1 demo.

---

## Meeting 8 — 02/19/2026 (Thu)

**Phase:** Sprint 1 Review / Sprint 2 Kickoff  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review — Completed Since Last Meeting (02/17 – 02/19)

- **Jimin Lee:**
  - Added React Router and fixed page URLs ([`9c3a6d7`](https://github.com/WSU-4110/Uni-Plan/commit/9c3a6d7))
  - Refactored CourseSearch to reusable component ([`d457151`](https://github.com/WSU-4110/Uni-Plan/commit/d457151))
  - Implemented FR-04: Sort search results ([`0296516`](https://github.com/WSU-4110/Uni-Plan/commit/0296516))
  - Implemented FR-03: Course filters — days, credits, instructor ([`33142fe`](https://github.com/WSU-4110/Uni-Plan/commit/33142fe))
  - Installed and configured Tailwind CSS ([`845e79b`](https://github.com/WSU-4110/Uni-Plan/commit/845e79b))
  - Applied responsive design to all pages (NR-04) ([`889eaab`](https://github.com/WSU-4110/Uni-Plan/commit/889eaab))
  - Fixed Backend package.json issues ([`b2717df`](https://github.com/WSU-4110/Uni-Plan/commit/b2717df))
  - Updated README architecture docs ([`e29a08d`](https://github.com/WSU-4110/Uni-Plan/commit/e29a08d))
- **Alyssa Mobley:**
  - Updated heading text from Korean to English ([`70d78bb`](https://github.com/WSU-4110/Uni-Plan/commit/70d78bb))

### Sprint 1 Summary
Sprint 1 delivered the foundational features: Login Page, Course Search, time slot parser, React Router, course filters/sort, Tailwind CSS responsive design, and FastAPI backend with authentication endpoints.

### Sprint 2 Planning
- Implement design patterns (Observer, Strategy, Builder, Singleton).
- Add error handling and user feedback components.
- Build Course Details modal.
- Start database integration.
- Create weekly schedule visualization.

### Sprint 2 Task Assignment
| Member | Task |
|--------|------|
| Jimin Lee | Observer pattern (course add/remove), WeeklySchedule component |
| Alyssa Mobley | Error message pop-up (FR-07), Course Details modal (FR-06) |
| Zachary Lukas | Builder pattern (QueryBuilder) |
| Nahyun Kim | Strategy pattern (time_slot_parser refactor) |
| Habib | Singleton pattern (AuthService) |

---

## Meeting 9 — 02/24/2026 (Tue)

**Phase:** Sprint 2  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review — Completed Since Last Meeting (02/19 – 02/24)
- **Alyssa Mobley:**
  - Finished error message pop-up component ([`8744ed6`](https://github.com/WSU-4110/Uni-Plan/commit/8744ed6), [`1544ada`](https://github.com/WSU-4110/Uni-Plan/commit/1544ada))
  - Completed Course Details Modal ([`6d0c7e0`](https://github.com/WSU-4110/Uni-Plan/commit/6d0c7e0))
  - Fixed fine UI details ([`ce59807`](https://github.com/WSU-4110/Uni-Plan/commit/ce59807))
- **Jimin Lee:**
  - Fixed modal scrollbar clipping issue in Edge browser ([`2280011`](https://github.com/WSU-4110/Uni-Plan/commit/2280011))
  - Synced pnpm-lock.yaml ([`436533b`](https://github.com/WSU-4110/Uni-Plan/commit/436533b))

### Discussion
- Reviewed error message pop-up — approved UX flow.
- Course Details Modal showing all relevant course information.
- Discussed remaining Sprint 2 tasks: design patterns, credit limit enforcement, DB integration.

### Plan for Next Meeting
- Alyssa: Implement exceeding 18-credit error warning.
- All: Begin working on design pattern implementations.
- Jimin: Start Observer pattern for course schedule management.

---

## Meeting 10 — 02/26/2026 (Thu)

**Phase:** Sprint 2  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review — Completed Since Last Meeting (02/24 – 02/26)
- Design pattern implementations in progress — no merged code yet.
- Team members researching and implementing their assigned design patterns locally.

### Discussion
- Reviewed design pattern requirements:
  - **Observer Pattern** (Jimin): Course add/remove events notify schedule components.
  - **Facade Pattern** (Alyssa): Simplify Course Details data retrieval.
  - **Builder Pattern** (Zachary): SQL query construction for flexible course searches.
  - **Strategy Pattern** (Nahyun): Interchangeable time slot parsing strategies.
- Discussed integration approach — patterns should enhance existing features, not replace them.
- Identified need for credit limit enforcement in the schedule builder.

### Plan for Next Meeting
- All: Complete and push design pattern implementations.
- Alyssa: Add exceeding 18-credit error and Facade pattern to CourseDetails.
- Jimin: Clean up dead code and fix deployment issues.
- Habib: Merge pending login logic from Sprint 1.

---

## Meeting 11 — 03/03/2026 (Tue)

**Phase:** Sprint 2  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review — Completed Since Last Meeting (02/26 – 03/03)
- **Alyssa Mobley:**
  - Added exceeding 18-credit error warning ([`3a91b13`](https://github.com/WSU-4110/Uni-Plan/commit/3a91b13))
  - Implemented Facade pattern on CourseDetails component ([`89af22c`](https://github.com/WSU-4110/Uni-Plan/commit/89af22c))
- **Jimin Lee:**
  - Removed dead code and fixed key prop warnings ([`e2c3c2c`](https://github.com/WSU-4110/Uni-Plan/commit/e2c3c2c))
  - Multiple Vercel deployment fixes ([`b9d92d3`](https://github.com/WSU-4110/Uni-Plan/commit/b9d92d3) – [`d16733a`](https://github.com/WSU-4110/Uni-Plan/commit/d16733a))

### Discussion
- Facade pattern successfully simplifies CourseDetails data access.
- Vercel deployment stabilized after multiple routing fixes.
- Remaining design patterns (Observer, Builder, Strategy, Singleton) need to be completed this week.

### Plan for Next Meeting
- All: Finish and push remaining design pattern implementations before Thursday.
- Jimin: Observer pattern + WeeklySchedule + MySchedule components.
- Zachary: Builder pattern for QueryBuilder.
- Nahyun: Strategy pattern for time_slot_parser.
- Habib:  Merge pending login logic from Sprint 1.

---

## Meeting 12 — 03/05/2026 (Thu)

**Phase:** Sprint 2  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review — Completed Since Last Meeting (03/03 – 03/05)
- **Jimin Lee:**
  - Implemented Observer pattern for course schedule add/remove ([`b6c3700`](https://github.com/WSU-4110/Uni-Plan/commit/b6c3700))
  - Created WeeklySchedule calendar grid component ([`0370580`](https://github.com/WSU-4110/Uni-Plan/commit/0370580))
  - Created MySchedule component with course list and Remove buttons ([`3b01a24`](https://github.com/WSU-4110/Uni-Plan/commit/3b01a24))
  - Added registeredCourses state with Add/Added toggle ([`9fcd5ae`](https://github.com/WSU-4110/Uni-Plan/commit/9fcd5ae))
- **Zachary Lukas:**
  - Implemented Builder pattern for QueryBuilder ([`07e41ee`](https://github.com/WSU-4110/Uni-Plan/commit/07e41ee) – [`b43be79`](https://github.com/WSU-4110/Uni-Plan/commit/b43be79))
- **Nahyun Kim:**
  - Applied Strategy pattern to time_slot_parser ([`5b618a1`](https://github.com/WSU-4110/Uni-Plan/commit/5b618a1))


### Discussion
- WeeklySchedule grid visualization working — courses display in correct time slots.
- Need to integrate frontend with real backend/database instead of mock data.

### Plan for Next Meeting
- Nahyun: Set up backend folder structure, create courses router, DB connection.
- Zachary: Implement save/load plan endpoints using QueryBuilder.
- Habib: Implement login API with bcrypt password hashing.
- Jimin: Configure Vercel deployment for React + FastAPI monorepo, integrate frontend login.
- Alyssa: Improve course search UI with multiple search fields.

---

## Meeting 13 — 03/10/2026 (Tue)

**Phase:** Sprint 2  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review — Completed Since Last Meeting (03/05 – 03/10)
- **Habib:**
  - Implemented login API with bcrypt password hashing ([`062ae0a`](https://github.com/WSU-4110/Uni-Plan/commit/062ae0a))
- **Nahyun Kim:**
  - Created backend folder structure ([`ee94c85`](https://github.com/WSU-4110/Uni-Plan/commit/ee94c85))
  - Added courses router and registered in main app ([`0555a51`](https://github.com/WSU-4110/Uni-Plan/commit/0555a51), [`cf14b92`](https://github.com/WSU-4110/Uni-Plan/commit/cf14b92))
  - Added database connection helper ([`0346d2d`](https://github.com/WSU-4110/Uni-Plan/commit/0346d2d))
  - Added meeting days, time, and location to course search results ([`99c9ce1`](https://github.com/WSU-4110/Uni-Plan/commit/99c9ce1) – [`09c8239`](https://github.com/WSU-4110/Uni-Plan/commit/09c8239))
  - Added shared test user for authentication ([`d696b83`](https://github.com/WSU-4110/Uni-Plan/commit/d696b83))
- **Jimin Lee:**
  - Configured Vercel deployment for React + FastAPI monorepo ([`fc0b41c`](https://github.com/WSU-4110/Uni-Plan/commit/fc0b41c), [`6f11e6a`](https://github.com/WSU-4110/Uni-Plan/commit/6f11e6a))
  - Added login logic in frontend to call FastAPI server ([`70f0cb2`](https://github.com/WSU-4110/Uni-Plan/commit/70f0cb2))
  - Fixed bcrypt compatibility issues ([`c1f664e`](https://github.com/WSU-4110/Uni-Plan/commit/c1f664e))
- **Alyssa Mobley:**
  - Modified search function to have 3 text input fields ([`9f4d73e`](https://github.com/WSU-4110/Uni-Plan/commit/9f4d73e))
- **Zachary Lukas:**
  - Initialized save/load router ([`709e23b`](https://github.com/WSU-4110/Uni-Plan/commit/709e23b))
  - Implemented save route with SQL queries ([`476a4b5`](https://github.com/WSU-4110/Uni-Plan/commit/476a4b5) – [`97d0770`](https://github.com/WSU-4110/Uni-Plan/commit/97d0770))

### Discussion
- Backend now live: login, course search, and save/load endpoints all functional.
- Frontend successfully calling FastAPI backend for authentication.
- Course search returns full details including meeting days, time, and location.
- Discussed implementing conflict detection, timetable visualization, and plan save from frontend.

### Plan for Next Meeting
- Jimin: Implement conflict detection (FR-08), WeeklySchedule timetable, HomePage layout update.
- Nahyun: Refactor plan storage, implement load endpoint, migrate auth to database.
- Zachary: Improve save/load with search by course_id, /load router.
- All: Prepare for Sprint 2 demonstration.

---

## Meeting 14 — 03/12/2026 (Thu)

**Phase:** Sprint 2 Review  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review — Completed Since Last Meeting (03/10 – 03/12)
- **Jimin Lee:**
  - Added courseUtils for meeting day/time parsing ([`3f1106a`](https://github.com/WSU-4110/Uni-Plan/commit/3f1106a))
  - Built WeeklySchedule timetable component ([`c9e7855`](https://github.com/WSU-4110/Uni-Plan/commit/c9e7855))
  - Implemented conflict detection and visualization (FR-08) ([`532df11`](https://github.com/WSU-4110/Uni-Plan/commit/532df11))
  - Updated HomePage layout with WeeklySchedule panel ([`18e8fce`](https://github.com/WSU-4110/Uni-Plan/commit/18e8fce))
  - Added total credits display and empty timetable default ([`048b0d3`](https://github.com/WSU-4110/Uni-Plan/commit/048b0d3), [`646969e`](https://github.com/WSU-4110/Uni-Plan/commit/646969e))
  - Implemented save plan handler with POST to /api/plans/save ([`3f1e2d5`](https://github.com/WSU-4110/Uni-Plan/commit/3f1e2d5))
  - Stored userId in localStorage for session management ([`423aa5e`](https://github.com/WSU-4110/Uni-Plan/commit/423aa5e))
  - Fixed codebase for local host deployment ([`d7fc8db`](https://github.com/WSU-4110/Uni-Plan/commit/d7fc8db))
- **Nahyun Kim:**
  - Refactored plan storage and migrated auth to database ([`13b2a7c`](https://github.com/WSU-4110/Uni-Plan/commit/13b2a7c))
  - Added plan save/load service layer ([`40edec2`](https://github.com/WSU-4110/Uni-Plan/commit/40edec2) – [`cf2788b`](https://github.com/WSU-4110/Uni-Plan/commit/cf2788b))
  - Moved database credentials to environment variables ([`985138a`](https://github.com/WSU-4110/Uni-Plan/commit/985138a))
  - Updated load endpoint to use query parameters ([`73118e7`](https://github.com/WSU-4110/Uni-Plan/commit/73118e7))
- **Zachary Lukas:**
  - Added search by course_id ([`e28a38e`](https://github.com/WSU-4110/Uni-Plan/commit/e28a38e))
  - Implemented SQL search and JSON return ([`f0d0938`](https://github.com/WSU-4110/Uni-Plan/commit/f0d0938))
  - Added /load router ([`4758e4f`](https://github.com/WSU-4110/Uni-Plan/commit/4758e4f))

### Sprint 2 Summary
Sprint 2 delivered: design patterns (Observer, Facade, Builder, Strategy, Singleton), real database integration with PostgreSQL, authentication with bcrypt password hashing, course search from DB with full details, save/load plan functionality, WeeklySchedule timetable visualization, conflict detection (FR-08), and Vercel deployment configuration.

### Discussion
- Sprint 2 demo preparation — confirmed all features working on local host.
- Identified next priorities: Neon DB migration and Sprint 3 feature planning.

### Plan for Next Sprint Period
- Nahyun: Migrate local PostgreSQL to Neon (cloud-hosted DB).
- Jimin: Implement saved plan restoration (FR-11).
- All: Plan Sprint 3 features after spring break.

---

## Meeting 15 — 03/24/2026 (Tue)

**Phase:** Sprint 3 Kickoff  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review — Completed Since Last Meeting (03/12 – 03/24)
- **Nahyun Kim:**
  - Set up Neon DB and imported local database to cloud ([`a2c3d8c`](https://github.com/WSU-4110/Uni-Plan/commit/a2c3d8c))
- **Jimin Lee:**
  - Implemented saved plan restoration on HomePage mount (FR-11) ([`e098465`](https://github.com/WSU-4110/Uni-Plan/commit/e098465))

### Discussion
- Neon DB successfully migrated — all data accessible from cloud.
- Saved plan auto-restores when user logs in — improved UX.

### Sprint 3 Planning
- PDF export functionality
- Quick Planner (auto-scheduler)
- Admin panel
- Available seats display
- Search improvements and accessibility
- Database integration for remaining features

### Plan for Next Meeting
- All: Complete unit tests for Assignment 6 by Thursday.
- Jimin: Set up CI pipeline with GitHub Actions.
- Start Sprint 3 feature development after unit tests are submitted.

---

## Meeting 16 — 03/26/2026 (Thu)

**Phase:** Sprint 3  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review — Completed Since Last Meeting (03/24 – 03/26)
- **Jimin Lee:**
  - Fixed DB connection and login credentials handling ([`473fe4a`](https://github.com/WSU-4110/Uni-Plan/commit/473fe4a), [`58b1fe4`](https://github.com/WSU-4110/Uni-Plan/commit/58b1fe4))

### Discussion
- Reviewed DB connection stability after Neon migration.
- Discussed Sprint 3 feature priorities and timeline.

### Sprint 3 Task Assignment
| Member | Task |
|--------|------|
| Jimin Lee | Quick Planner UI, Compare Plans, Admin Panel frontend, DB integration (FR-30) |
| Alyssa Mobley | PDF export (FR-10), Available Seats display |
| Zachary Lukas | Schedule Generator endpoint, Load Plan logic |
| Nahyun Kim | Seating info in search results, Admin endpoints, Schedule data fixes |
| Habib | Admin override endpoint (FR-18) |

### Plan for Next Meeting
- Alyssa: Start PDF export implementation.
- Jimin: Begin FR-30 database integration and Vercel routing fixes.
- Zachary: Create schedule generator module.

---

## Meeting 17 — 03/31/2026 (Tue)

**Phase:** Sprint 3  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review — Completed Since Last Meeting (03/26 – 03/31)
- **Alyssa Mobley:**
  - Finished base of PDF export function ([`d27d903`](https://github.com/WSU-4110/Uni-Plan/commit/d27d903))
  - Completed PDF export functionality ([`1776a98`](https://github.com/WSU-4110/Uni-Plan/commit/1776a98))
- **Jimin Lee:**
  - Fixed PDF export: prevented page split, improved layout, fixed login 405 error ([`68a20f4`](https://github.com/WSU-4110/Uni-Plan/commit/68a20f4))

### Discussion
- PDF export working — generates clean schedule PDF with course details.
- Discussed remaining Sprint 3 features: DB integration, Quick Planner, admin panel.
- Need to fix Vercel deployment routing for API endpoints.

### Plan for Next Meeting
- Jimin: Implement FR-30 database integration, fix Vercel routing.
- Zachary: Build schedule generator with database queries.
- Nahyun: Work on admin endpoints.
- Habib: Start admin override endpoint (FR-18).

---

## Meeting 18 — 04/02/2026 (Thu)

**Phase:** Sprint 3  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review — Completed Since Last Meeting (03/31 – 04/02)
- **Jimin Lee:**
  - Implemented FR-30 database integration ([`74f1781`](https://github.com/WSU-4110/Uni-Plan/commit/74f1781))
  - Fixed DB connection to use DATABASE_URL from .env ([`0587b67`](https://github.com/WSU-4110/Uni-Plan/commit/0587b67))
  - Restored term dropdown and original placeholders in CourseSearch ([`7b8fa2c`](https://github.com/WSU-4110/Uni-Plan/commit/7b8fa2c))
  - Fixed Vercel routing for API endpoints ([`3e308cc`](https://github.com/WSU-4110/Uni-Plan/commit/3e308cc))
  - Added missing dependencies to Vercel requirements ([`0eff895`](https://github.com/WSU-4110/Uni-Plan/commit/0eff895))
- **Zachary Lukas:**
  - Created generator module for schedule building ([`16c3afb`](https://github.com/WSU-4110/Uni-Plan/commit/16c3afb))
  - Built endpoint and database query logic ([`4e601e1`](https://github.com/WSU-4110/Uni-Plan/commit/4e601e1))
  - Implemented schedule builder algorithm ([`2079660`](https://github.com/WSU-4110/Uni-Plan/commit/2079660))

### Discussion
- Database integration live — course search now pulls from Neon PostgreSQL.
- Vercel deployment fixed — API routes working correctly.
- Schedule generator module in progress — needs to handle conflict-free combinations.
- Quick Planner UI and admin panel are next priorities.

### Plan for Next Meeting
- Jimin: Build Quick Planner UI (save/load, regenerate), auto-load plan on login, compare plans.
- Nahyun: Implement admin endpoints (role-based auth, student plan lookup).
- Alyssa: Start available seats feature.

---

## Meeting 19 — 04/07/2026 (Tue)

**Phase:** Sprint 3  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review — Completed Since Last Meeting (04/02 – 04/07)
- **Jimin Lee:**
  - Built Quick Planner UI with save/load and regenerate plans ([`1553b62`](https://github.com/WSU-4110/Uni-Plan/commit/1553b62))
  - Auto-load saved plan on login, removed manual Load Plan button ([`abe4a08`](https://github.com/WSU-4110/Uni-Plan/commit/abe4a08))
  - Added side-by-side plan comparison in Quick Planner ([`181adf4`](https://github.com/WSU-4110/Uni-Plan/commit/181adf4))
  - Improved compare modal time-label readability ([`76e7706`](https://github.com/WSU-4110/Uni-Plan/commit/76e7706))
  - Added admin login flow and admin panel with student schedule lookup ([`5927d67`](https://github.com/WSU-4110/Uni-Plan/commit/5927d67))
- **Nahyun Kim:**
  - Included user role in auth lookup ([`b9a5d0c`](https://github.com/WSU-4110/Uni-Plan/commit/b9a5d0c))
  - Added role to login responses ([`367bc21`](https://github.com/WSU-4110/Uni-Plan/commit/367bc21))
  - Created admin router with student plan lookup endpoint ([`e0d6637`](https://github.com/WSU-4110/Uni-Plan/commit/e0d6637), [`260c765`](https://github.com/WSU-4110/Uni-Plan/commit/260c765))
  - Registered admin router ([`554065e`](https://github.com/WSU-4110/Uni-Plan/commit/554065e))
  - Fixed HHMM time format for course times ([`e62dde4`](https://github.com/WSU-4110/Uni-Plan/commit/e62dde4))
  - Merged PR [#82](https://github.com/WSU-4110/Uni-Plan/pull/82)


### Discussion
- Quick Planner fully functional — generates Plan A / Plan B, users can compare side-by-side.
- Admin panel working — admins can log in and look up student schedules.
- Admin override endpoint created — needs refactoring for code quality.
- Discussed remaining Sprint 3 tasks: available seats, search improvements, seating info.

### Plan for Next Meeting
- Nahyun: Add seating information to course search results.
- Zachary: Improve generator with proper pathing and load plan logic.
- Jimin: Fix search edge cases, add pagination.
- Alyssa: Implement available seats display.

---

## Meeting 20 — 04/09/2026 (Thu)

**Phase:** Sprint 3 Review  
**Attendees:** Jimin Lee, Alyssa Mobley, Zachary Lukas, Nahyun Kim

### Review — Completed Since Last Meeting (04/07 – 04/09)
- **Nahyun Kim:**
  - Added seating information to course search results ([`e842bf5`](https://github.com/WSU-4110/Uni-Plan/commit/e842bf5))
  - Added seating info to plan load responses ([`f23b79e`](https://github.com/WSU-4110/Uni-Plan/commit/f23b79e))
- **Zachary Lukas:**
  - Updated schedule generator with bug fixes ([`a760c3d`](https://github.com/WSU-4110/Uni-Plan/commit/a760c3d), [`5a3f1d0`](https://github.com/WSU-4110/Uni-Plan/commit/5a3f1d0))
  - Added proper pathing for Uvicorn testing ([`1fbfff6`](https://github.com/WSU-4110/Uni-Plan/commit/1fbfff6))
  - Implemented Load Plan endpoint and logic ([`5a12028`](https://github.com/WSU-4110/Uni-Plan/commit/5a12028), [`fdd73f0`](https://github.com/WSU-4110/Uni-Plan/commit/fdd73f0))
- **Jimin Lee:**
  - Fixed search returning no results when both course and CRN are entered ([`a65a0c4`](https://github.com/WSU-4110/Uni-Plan/commit/a65a0c4))
  - Added pagination to course search results — 10 per page ([`ce54168`](https://github.com/WSU-4110/Uni-Plan/commit/ce54168))
- **Alyssa Mobley:**
  - Implemented available seats functionality ([`665855d`](https://github.com/WSU-4110/Uni-Plan/commit/665855d) – [`27f5e84`](https://github.com/WSU-4110/Uni-Plan/commit/27f5e84))


### Sprint 3 Summary
Sprint 3 delivered: PDF export, Quick Planner with auto-scheduler and plan comparison, admin panel with student schedule lookup, admin override endpoint (FR-18), available seats display, seating information in search results, search pagination, search bug fixes, and Neon DB cloud integration.

### Discussion
- All Sprint 3 features implemented and functioning.
- Final tasks remaining: accessibility improvements, mobile login handling, schedule rendering fixes.
- Discussed final presentation preparation and codebase cleanup.

### Remaining Tasks (Post-Meeting)
- Alyssa: Fix accessibility issues (PR [#97](https://github.com/WSU-4110/Uni-Plan/pull/97))
- Nahyun: Correct weekly schedule course time block placement and plan service data loading (PR [#99](https://github.com/WSU-4110/Uni-Plan/pull/99))
- Jimin: Improve login input handling on mobile, fix schedule rendering issues ([`7a3d9b3`](https://github.com/WSU-4110/Uni-Plan/commit/7a3d9b3), [`2fdab80`](https://github.com/WSU-4110/Uni-Plan/commit/2fdab80))
