# Sprint 2
 
- [Sprint Planning](#sprint-planning)
- [Scrum Meeting #1](#scrum-meeting-1)
- [Scrum Meeting #2](#scrum-meeting-2)
- [Scrum Meeting #3](#scrum-meeting-3)
- [Scrum Meeting #4](#scrum-meeting-4)
- [Sprint 2 Retrospective](#sprint-2-retrospective)
 
---
 
### - Sprint Goal
 
The primary goal of Sprint 2 was to connect the frontend and backend systems into a working end-to-end application. This included wiring the questionnaire to the trip generation engine, integrating live data ingestion from Google Places and Yelp, implementing a functional authentication system, and continuing to refine the frontend UI.
 
By the end of Sprint 2, the team aimed to have a fully functional trip generation flow where a user could complete the questionnaire and receive a real, database-backed itinerary, with login and logout working end-to-end.

### - Planned Deliverables
 
- Frontend and backend integration for trip generation
- Live API ingestion (Google Places, Yelp)
- Functional user authentication (login, logout, registration)
- Questionnaire connected to backend scoring engine
- Continued UI refinement
---

# Sprint Planning


*February 24, 2026*

**Attendance:**
Hayden, Anderson, Raka, Nathaniel


### - Initial Task Assignments

**General**
- Connect frontend questionnaire to backend API
- Begin live data ingestion from Google Places and Yelp
- Continue UI refinement across pages


### - Individual Responsibilities

**Raka**
- Improve questionnaire UI
- Create UML diagram to guide frontend/backend integration

**Anderson**
- Wire trip generation backend to frontend
- Expand data ingestion to support more categories and cities
- Continue backend API development 

**Nathaniel**
- Account and login creation
- Storing login credentials
- Implement logout button 

**Hayden**
- Continue questionnaire UI development
- Research and plan for frontend integration

**Muq**
- Frontend UI refinement
- Standardize CSS theme

**Abdu**
- Frontend development and UI improvements

---

# Scrum Meeting 1

*March 3/3/2026*

**Attendance**
Hayden, Anderson, Nathaniel, Muq, Raka

### - Progress Update
 
**Anderson**
- Added Yelp API support alongside Google Places
- Expanded database ingestion pipeline to support multiple data sources
 
**Nathaniel**
- Completed account login backend implementation
- Will integrate authentication with the frontend
 
**Muq**
- Standardized CSS theme for consistent styling across pages
- Working on light/dark mode support
 
**Hayden**
- Continued HTML and frontend research
- Improving questionnaire structure and UI
 
**Raka**
- Improved questionnaire UI
- Working on UML diagram to align questionnaire values with backend
 

### - Next Steps
 
**Anderson**
- Continue expanding data ingestion
- Begin wiring trip generation to frontend
 
**Nathaniel**
- Integrate authentication with frontend
- Implement logout button
 
**Hayden**
- Continue questionnaire UI development
 
**Raka**
- Develop more in-depth questionnaire page
- Complete backend/frontend alignment for questionnaire
 
**Muq**
- Continue UI improvements
- Ensure page functionality works as intended
 
---

# Scrum Meeting 2
 
*March 9, 2026*
 
**Attendance:**
Hayden, Anderson, Nathaniel, Abdu, Raka
 
### - Progress Update
 
**Anderson**
- Trip generation backend functional
- Scoring and ranking engine producing itineraries from database
- Backend API routes tested
 
**Nathaniel**
- Authentication backend nearly complete
- Login and registration endpoints operational
 
**Raka**
- Questionnaire prototype connected to backend values
- Questionnaire UI improvements underway
 
**Hayden**
- Questionnaire frontend development ongoing
- Continued frontend research
 
**Abdu**
- Frontend styling improvements
- Sample trips page refinements
 
### - Next Steps
 
**Anderson**
- Complete end-to-end trip generation flow from questionnaire to results
- Fix any remaining API ingestion issues
 
**Nathaniel**
- Finish integrating auth with frontend
- Implement functional logout
 
**Hayden**
- Finalize questionnaire UI
 
**Raka**
- Polish questionnaire page
 
**Abdu**
- Continue frontend refinement

---
 
# Scrum Meeting 3
 
*March 16, 2026*
 
**Attendance:**
Hayden, Anderson, Nathaniel, Raka
 
### - Progress Update
 
**Anderson**
- Trip generation engine complete and producing real itineraries
- Backend fully connected to Google Places and Yelp data
- API routes stable and tested
 
**Nathaniel**
- Authentication backend complete with secure password hashing
- JWT token management implemented
- Frontend integration in progress
 
**Raka**
- Questionnaire page significantly improved
- Questionnaire values aligned with backend scoring logic
 
**Hayden**
- Questionnaire UI nearly complete
- Continued frontend fixes
 
 
### - Next Steps
 
**Anderson**
- Complete full questionnaire → generation → results flow
- Prepare for Sprint 3 integration sprint
 
**Nathaniel**
- Complete auth frontend integration for Sprint 3
- Implement logout button on frontend
 
**Hayden**
- Final questionnaire UI polish
 
**Raka**
- Continue questionnaire refinement
 
---
 
# Scrum Meeting 4
 
*March 23, 2026*
 
**Attendance:**
Hayden, Anderson, Nathaniel, Raka, Muq
 
### - Progress Update
 
**Anderson**
- End-to-end trip generation flow working from questionnaire to results page
- Live data being served from database to frontend
 
**Nathaniel**
- Auth frontend integration complete
- Login and registration fully functional from the browser
 
**Hayden**
- Questionnaire UI finalized
- Frontend wiring for trip generator command completed
 
**Raka**
- Sign up and sign in page UI completed
- Additional page fixes across the site
 
**Muq**
- Final UI refinements for Sprint 2
 
### - Next Steps
 
- Begin Sprint 3
- Focus on edit trips functionality, UI polish, and final integration
 
---
 
# Sprint 2 Retrospective
 
### - What Went Well
 
- The backend trip generation engine was completed and producing real, database-backed itineraries by the end of the sprint.
- Yelp and Google Places integrations were both operational, significantly expanding the pool of available activities.
- Authentication backend was fully implemented with secure password hashing and JWT token management.
- The questionnaire was successfully connected to the backend scoring engine.
- Individual team members made clear progress within their assigned areas.
 
### - What Could Be Improved
 
- Frontend and backend integration took longer than expected, we ended up pushing some deliverables into Sprint 3.
- Communication about integration points between the auth system and the trip generation flow needed improvement.
- Some UI components were developed independently without enough coordination, leading to inconsistent styling.
- The logout functionality and full auth frontend integration were not fully completed within the sprint.
 
### - Action Items for Next Sprint
 
- Complete full end-to-end integration: questionnaire -> trip generation -> results page.
- Finish auth frontend integration including login, logout, and protected routes.
- Polish the trip detail page to display rich activity information.
- Begin implementing edit trip functionality.
 
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               