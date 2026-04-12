# Sprint 3

- [Sprint Planning](#sprint-planning)
- [Scrum Meeting #1](#scrum-meeting-1)
- [Scrum Meeting #2](#scrum-meeting-2)
- [Scrum Meeting #3](#scrum-meeting-3)
- [Scrum Meeting #4](#scrum-meeting-4)
- [Sprint 3 Retrospective](#sprint-3-retrospective)

---

### - Sprint Goal

The primary goal of Sprint 3 was to complete end-to-end functionality, polish the user experience, and prepare the application for our final presentation. This included finishing frontend/backend integration for trip generation and authentication, implementing the edit trips page with full CRUD functionality, adding drag-and-drop reordering, activity swap suggestions, and producing final documentation.

By the end of Sprint 3, TripTailor would be a fully functional travel planning application capable of generating, displaying, and editing personalized itineraries.

### - Planned Deliverables

- Full frontend/backend integration for trip generation and authentication
- Edit trip page with delete, swap, add, and drag-to-reorder functionality
- Activity detail view with expanded information
- Notes on activities
- Randomized activity recommendations
- Export itinerary as PDF
- README and INSTALLATION documentation
- Final UI polish

---

# Sprint Planning

*March 24, 2026*

**Attendance:**
Anderson, Nathaniel, Hayden, Raka

### - Review of Sprint 2 Work Completed

**Anderson**
- Trip generation backend fully operational
- Questionnaire connected to backend scoring engine

**Nathaniel**
- Authentication backend complete, beginning frontend integration

**Hayden**
- Trip generator command implemented on the frontend

**Raka**
- Sign up page, sign in page UI and code completed
- Fixed several pages and bottom site sections

**Abdu**
- Recovering from illness (COVID), minimal contributions this week

### - Initial Task Assignments

**Anderson**
- Complete edit trips page — delete, swap, add activity functionality
- Fine-tune itinerary generation results

**Nathaniel**
- Complete sign in/sign up frontend integration
- Implement functional logout button

**Hayden**
- Fix frontend issues
- Establish logic for trip editing

**Raka**
- Logout button UI
- UI polishing across pages

**Muq**
- Frontend UI suggestions and improvements

**Abdu**
- Fine-tune UI once recovered

---

# Scrum Meeting 1

*March 30, 2026*

**Attendance:**
Anderson, Nathaniel, Hayden, Raka

### - Progress Update

**Anderson**
- Itinerary generation fully wired to frontend
- Trip results page displaying real data from database
- Backend itinerary endpoints expanded with richer activity data

**Nathaniel**
- Sign in and sign up fully integrated with frontend
- JWT token storage and protected route logic implemented
- Redirect after login working

**Hayden**
- Frontend trip editing logic outlined
- Continued frontend fixes and cleanup

**Raka**
- Logout button UI implemented
- Questionnaire UI improvements underway

### - Next Steps

**Anderson**
- Build edit trips page — delete, swap, add, and reorder activities
- Add activity detail view (address, ratings, maps link)
- Add notes functionality to activities

**Nathaniel**
- Add functional logout button to header
- Implement redirect logic for protected pages

**Hayden**
- Continue various bug fixes
- Code review for edit trips design

**Raka**
- Continue questionnaire and UI polish


---

# Scrum Meeting 2

*April 7, 2026*

**Attendance:**
Hayden, Nathaniel, Anderson, Raka, Muq

### - Progress Update

**Anderson**
- Edit trips page completed with delete, swap, add activity, and inline edit functionality
- Activity detail view implemented showing address, ratings, badges, maps links
- Notes feature added to activities
- Drag-to-reorder implemented within and across days using dnd-kit
- Alternates endpoint built to power swap suggestions
- Randomized recommendations implemented

**Nathaniel**
- Redirect logic implemented — login now returns users to the page they came from
- Sign in/sign up fully functional end-to-end

**Hayden**
- Edit trip page logic design and code review

**Raka**
- Questionnaire UI improvements
- Login flow debugging and UI fixes

**Muq**
- UI improvement suggestions and frontend feedback

### - Next Steps

**Anderson**
- Add export as PDF functionality
- Write README and INSTALLATION documentation
- Repo cleanup

**Nathaniel**
- Password reset page

**Muq**
- Improving explore trips page to usable version

**Hayden**
- Code review

**Raka**
- Final UI polish

---

# Scrum Meeting 3

*April 12, 2026*

**Attendance:**
Anderson, Hayden, Nathaniel, Raka, Abdu, Muq

### - Progress Update

**Anderson**
- Export as PDF implemented
- Cross-day drag-and-drop saving fixed
- README.md and INSTALLATION.md written
- Repo cleaned up — removed unused files and dead code
- All open GitHub issues reviewed and closed

**Nathaniel**
- Redirection logic finalized

**Hayden**
- Final code reviews completed

**Raka**
- Questionnaire UI final polish

**Abdu**
- Contact page improvements

**Muq**
- Final UI feedback and review

### - Next Steps

- Final PR from dev to main
- Presentation preparation meeting scheduled for April 13

---

# Scrum Meeting 4 — Presentation Preparation

*April 13, 2026*

**Attendance:**



---

# Sprint 3 Retrospective

### - What Went Well

- The edit trips page was fully implemented with delete, swap, add, drag-to-reorder across days, inline editing, and notes — significantly exceeding the original scope.
- Authentication was fully integrated end-to-end with proper redirect logic.
- The activity detail view provides rich information including ratings, cost, duration, address, phone, and direct maps links.
- Randomized recommendations ensure users see fresh suggestions on every interaction.
- The export as PDF feature was added cleanly using browser print functionality with print-specific styles.
- The codebase was cleaned up significantly — removing dead code and placeholder files.
- README and INSTALLATION documentation were completed to production quality.

### - What Could Be Improved

- Cross-day drag-and-drop required several iterations to resolve database constraint conflicts, consuming more time than expected.
- Some frontend components were developed independently across branches, leading to merge conflicts and duplicate implementations.
- The hosted database and live deployment goals were deferred due to time constraints.
- More consistent code reviews earlier in the sprint would have caught integration issues sooner.

### - Action Items / Future Work

- Deploy to a hosted environment (Vercel for frontend, Railway for backend, Supabase for database)
- Implement password reset functionality
- Add trip title editing
- Expand city coverage with more pre-seeded data