# Sprint 1 Planning

## Sprint 1 Goal
Build the foundational frontend and backend structure for UniPlan, including the Login Page, Course Search, time slot parser, page routing, and initial deployment.

---

## Sprint Details
- **Sprint Duration:** 02/10/2026 – 02/19/2026
- **Meetings:** 4 scrum meetings (02/10, 02/12, 02/17, 02/19)
- **Location:** In-person / Microsoft Teams

**Participants:**
- Jimin Lee (Scrum Master)
- Alyssa Mobley
- Zachary Lukas
- Nahyun Kim
- MD HR Rahman

---

## Sprint 1 User Stories & Tasks

### FR-01 — Login Page
> As a student, I want to log in with my credentials so that I can access my personalized dashboard.

**Tasks:**
- Build Login Page UI with WSU branding (Alyssa)
- Add CSS styling and responsive layout (Alyssa, Jimin)
- Implement backend login/logout logic with fake users (Habib)
- Migrate backend from Express to FastAPI (Habib)
- Add React Router for page navigation (Jimin)

### FR-02 — Course Search
> As a student, I want to search for courses by keyword so that I can find available classes quickly.

**Tasks:**
- Create CourseSearch component with mock data (Alyssa)
- Refactor CourseSearch as reusable component (Jimin)

### FR-03 — Course Filters
> As a student, I want to filter courses by days, credits, and instructor so that I can narrow my search.

**Tasks:**
- Add filter dropdowns for days, credits, instructor (Jimin)
- Update mock data to include all filterable fields (Jimin)

### FR-04 — Sort Search Results
> As a student, I want to sort search results by different criteria so that I can find courses more efficiently.

**Tasks:**
- Implement sort functionality on search results (Jimin)

### NR-04 — Responsive Design
> As a user, I want the application to work well on different screen sizes.

**Tasks:**
- Install and configure Tailwind CSS (Jimin)
- Apply responsive design to LoginPage, HomePage, CourseSearch (Jimin)

### Time Slot Parser
> As a developer, I need a parser to convert raw course schedule data into structured objects.

**Tasks:**
- Implement JavaScript time slot parser (Zachary)
- Implement Python time_slot_parser (Nahyun)

### Infrastructure
- Set up pnpm monorepo structure (Jimin)
- Initialize React project with Vite (Jimin)
- Configure Vercel deployment (Jimin)
- Add PR template and .gitignore (Jimin)

---

## Sprint 1 Task Ownership

| Member | Issues / Tasks |
|--------|---------------|
| Jimin Lee | Project setup, React Router, FR-03, FR-04, NR-04, Tailwind CSS, Vercel config |
| Alyssa Mobley | Login Page UI (FR-01), Course Search component (FR-02) |
| Zachary Lukas | Time slot parser (JavaScript) |
| Nahyun Kim | Time slot parser (Python) |
| MD HR Rahman | Backend login/logout, Express → FastAPI migration |

---

## Branches Created
| Branch | Created | Owner |
|--------|---------|-------|
| `sprint1_issue#26_clicelee` | 02/12 | Jimin Lee |
| `sprint1_issue#2_alyssamoble2004` | 02/15 | Alyssa Mobley |
| `sprint1_issue#19_ZacharyLukas` | 02/16 | Zachary Lukas |
| `sprint1_issue#3_alyssamoble2004` | 02/17 | Alyssa Mobley |
| `sprint1_issue#19_NahyunKim` | 02/17 | Nahyun Kim |
| `sprint1_issue#5_clicelee` | 02/18 | Jimin Lee |
| `sprint1_issue#6_clicelee` | 02/18 | Jimin Lee |
| `sprint1_issue#18_clicelee` | 02/18 | Jimin Lee |
| `sprint1_issue#17_clicelee` | 02/19 | Jimin Lee |
| `sprint1_issue#32_MHRO1Habib` | 02/19 | MD HR Rahman |

---

## Sprint 1 Deliverables
- Login Page with WSU branding and responsive layout
- Course Search component with mock data
- Course filters (days, credits, instructor) and sort functionality
- Time slot parsers (JS + Python)
- React Router with page navigation
- Tailwind CSS responsive design
- FastAPI backend with login/logout endpoints
- Vercel deployment configuration
- pnpm monorepo project structure
