# Minutes of Meeting Records

## Meeting 1 
* Date: 18th February, 2026
* Time: 11:15-38am
* Where: Bragg 2.07
* Meeting Attendees: Mimi W., Farhad R., Alexander N., Dingchen M.
* Minute-taker: Mimi W.

### Agenda Summary
* Meet group members
* Personas and User Stories
* Frontend and backend languages

### Discussion Points
* Discussed about personas and user stories
* Allocation of personas and user stories
* Agreed on a group meeting at least once week
* Agreed on meeting product owner
* Discussed about frontend and backend development options
  * Frontend: React, Vue, Angular
  * Backend: Flask (Python), TypeScript, Node.js 
* Briefly discussed types of testing (e.g., UI, unit, integration)

### Follow-up Actions
* Individually complete user stories and personas
* Book a meeting with product owner (Status: Booked)
* Research on existing websites

## Meeting 2
* Date: 25th February, 2026
* Time: 11:15-11:58am
* Where: Bragg 2.07
* Meeting Attendees: Mimi W., Farhad R., Alexander N., Dingchen M.
* Minute-taker: Dingchen M.

### Agenda Summary
* Review personas and user stories
* Allocate workload
* Frontend and backend language changes
* Plan sprint one

### Discussion Points
* Reviewed and critiqued each other's personas and user stories
* Each presented individual research of existing websites (**SEE: RESEARCH SECTION**)
* Separating workload:
  * Frontend -> Alex
  * Backend -> Farhad, Mimi
  * Testing -> Dingchen
* Look into testing frameworks (e.g., JEST, Mocha, Vitest)
* Develop UI wireframes and database schema

### Follow-up Actions
* Meet with product owner on Friday
* Start on UI wireframes and database schema

## First Meeting with Product Owner
* Date: 27th February, 2026
* Time: 14:00-14:30
* Where: Bragg 2.23
* Meeting Attendees: Mimi W., Farhad R., Alexander N., Dingchen M.

### Agenda Summary
* Project mark scheme clarifications
* Bring up about changing framework languages
* Other notes from meeting 1 and 2 

### Discussion Points
* Discussed about changing backend framework language 
* Asked for any clarifications regarding project mark scheme

### Follow-up Actions
* Continue with follow-up actions from meeting 2
* After this discussion, backend team decided on using Node.js (Javascript) for the backend development
* Continue to look into testing frameworks

## Meeting 3
* Date: 4th March, 2026
* Time: 11:15-38am
* Where: Bragg 2.07
* Meeting Attendees: Mimi W., Farhad R., Alexander N., Dingchen M.
* Minute-taker: Farhad R.

### Agenda Summary
* Discuss about sprint cycles
* Documentation
* Wireframe structure

### Discussion Points
* Filtered user stories to remove repetition
* Discuss about sprint 1 and set goals for next sprint (sprint 2)
* Discussion about wireframe structure (e.g., homepage, various dashboards for default user, client and professional)
* Defined testing frameworks
  * Unit testing -> Jest (LINK TO UNIT TESTING SECTION)
  * Integration testing -> Supertest (LINK TO INTEGRATION TESTING SECTION)
* Discussed about documentation
  * 1 master document containing all development parts
* Discussion about connecting the bridge between frontend and backend
  * Defined authentication flow
  * Defined necessary endpoints for sprint 1

### Follow-up Actions
* Start sprint 1
* Frontend
  * Refinements on wireframes
  * Start on actual website 
* Backend
  * Add endpoints for food diary and nutritional overview
  * Find a database or API to pull nutritional data of foods
* Tests
  * Diary and auth integration tests required
  * Diary unit tests (service, controller and validation) required

## Meeting 4
* Date: 11th March, 2026
* Time: 11:00-11:33
* Where: Bragg 2.07
* Meeting Attendees: Mimi W., Farhad R., Alexander N.
* Minute-taker: Alexander N.

### Agenda Summary
* Discuss about progress of sprint 1

### Discussion Points
* Discussed about current progress over past week (both frontend and backend)
  * Farhad:
    * Implementation of goals module
    * Database schema using Prisma
  * Alex:
    * Showed refined UI wireframe
  * Mimi:
    * Backend code for diary routes
* Backend team discussed future milestones from project schema
* Started discussions on integrating front and backend logic
* Resolved simple code issues as a group
* Planned out sprint 2
* Discussed about backend documentation

### Follow-up Actions
* Frontend: Develop a user dashboard
* Backend: Documentation and continue working on the code
* Testing: continue working on diary and auth integration tests

## Meeting 5
* Date: 18th March, 2026
* Time: 11:15-11:58
* Where: Bragg 2.07
* Meeting Attendees: Mimi W., Farhad R., Alexander N., Dingchen M.
* Minute-taker: Dingchen M.

### Agenda Summary
* Fix some issues during sprint 1
* Start sprint 2

### Discussion Points
* Backend members solved merge conflict in diary module
* Discussed about the user dashboard front-page based on UI wireframe seen in meeting 4

### Follow-up Actions
* Backend continue developing the modules
* Frontend continue working on developing features

## Meeting 6 (Retrospective Meeting 1)
* Date: 23rd March, 2026
* Time: 14:00-14:49
* Where: Bragg 2.07
* Meeting Attendees: Mimi W., Farhad R., Alexander N., Dingchen M.
* Note-taker: Mimi W.

### Agenda Summary
* Progress on frontend and backend code
* Documentation
* Linting

### What Went Well
* Frontend and backend have a working code
* Frontend website pages are implemented
* Diary and goals modules have been implemented in backend

### What Didn't
* Need to connect frontend and backend logic
* Backend still requires some feature implementations
* Deployment of backend 

### Next improvement actions
* Linter - checking code standards
* Unit tests for more backend modules
  * Mimi assist Dingchen with testing
* Continue working on documentation 
* Continue on refining pages in frontend
* Continue implementing the other backend features
* Start sprint 3 over Easter break
  * Modularise certain backend features
  * Continue connecting frontend with the remaining backend routing logic
  * Unit and integration testing (from restrospective notes)

## Easter break (virtual checkpoints and progress)
* Regular checkpoints made weekly as milestones in frontend and backend development
* Work on the improvement actions outlined in meeting retrospective
* Frontend and backend had developments over Easter
* Linter was set up to automatically fix issues (see [Coding Standards](https://github.com/RahimovFarhad/Healthy_Eating/wiki/Coding-Standards) page)

## Meeting 7
* Date: 28th April, 2026
* Time: 12:13-12:49
* Where: Bragg 2.07
* Meeting Attendees: Mimi W., Alexander N., Dingchen M.
* Minute-taker: Alexander N.

### Agenda Summary
* Catch up in-person after Easter break about frontend and backend progress
* Frontend changes in both UI and features

### Discussion Points
* Frontend page shown in discussion
  * Refined user dashboard, food diary, nutrition and messages section (primary features)
  * Minimal professionals page
  * New frontend recipes page (secondary feature)
* Attendees tested out the website and provided feedback
  * Provided feedback back as users (using some of the personas and their user stories)

### Follow-up Actions
* Continue developing new unit tests for the backend modules
* Use feedback to refine the website to further align with the user stories
* Considerations of the user stories and WCAG principles (flagged the critical Level A ones)

## Meeting 8 (Meeting + In-person User simulation)
* Date: 30th April, 2026
* Time: 13:00-13:53
* Where: Bragg 2.07
* Meeting Attendees: Mimi W., Farhad R., Alexander N., Dingchen M.
* Minute-taker: Farhad R.

### Agenda Summary
* Backend development on new features
* Testing and refinement
* Documentation
* User simulation (using personas and user stories)

### User Simulation (summary of everyone's points)
* Consistent colour palette overall 
* Labels and instructions are clear (Level A 3.3.2)
* Links have purpose (Level A 2.4.4)
* Most information and relationships are labelled (Level A 1.3.1)
* Homepage:
  * Clear signposting for users and professionals
  * Homepage is simplistic and not cluttered with information (the slogan was good, but more punchy one was suggested)
* User dashboard
  * Each tile gives a clear context and is not cluttered with information (numbers easier to scan through)
  * The nutritional overview "low on" flag is a useful indicator as a gentle nudge, such as "low on fibre"
    * Percentage bar coloured with red/amber/green is a nice visual and the alternative with the actual percentage is useful for users with colour blindness (but further refinements can be made to make, consider Level A 1.4.1)
  * Other gentle nudge about "not yet logged" is not overpowering the screen (aligning, especially with low-motivation persona)
  * Messaging system with professional is neatly laid out and easy to use

### Discussion Points
* Refinements made on recipes
* New backend features requires wiring to the frontend
* Other backend modules (client, goals, professional, meal-plans and recipes) are finished, and require tests
* Separated test workload between Mimi and Dingchen
* ESLint functionality shown and explained
* Attendees tested the refined website since last meeting
  * Provided feedback back as users (using some of the personas and their user stories) - see UI/UX testing for more details
  * Check for other WCAG criterion during refinements

### Follow-up Actions
* Wire new backend features to related frontend
* Develop the unit and integration tests
* Use feedback to refine the website to further align with the user stories
* Refine ESLint to align with Kotlin standards (as outlined in specification)

## Meeting 9
* Date: 4th May, 2026
* Time: 14:10-15:50
* Where: Edward Boyle Library
* Meeting Attendees: Mimi W., Farhad R., Alexander N., Dingchen M.
* Minute-taker: Mimi W.

### Agenda Summary
* Backend tests
* Frontend and backend features
* Finalised primary features on user dashboard
* Refinements on the secondary feature (recipes)
* ESLint

### Discussion Points
* Attendees tested refined website and provided feedback
* New changes made to recipes feature
* Testing members discussed about the tests

### Follow-up Actions
* Further refinements on frontend and backend 
* Continue working on unit and integration tests
* Final modifications to ESLint to be added
* Aim for these to be done before next meeting

## Meeting 10 (Meeting + Retrospective Meeting 2)
* Date: 6th May, 2026
* Time: 11:00-13:34, 14:33-16:21
* Where: Bragg 2.07
* Meeting Attendees: Mimi W., Farhad R., Alexander N., Dingchen M.
* Minute-taker: Farhad R.
* Note-taker (for retrospective): Dingchen M.

### Agenda Summary
* Finalising any loose-ends (frontend and backend)
* Retrospective
* Used the day to make any last refinements to the website
* Brief user simulation to check website (fixes were made since last user simulation and flagged some minor points that could easily be fixed)

### What Went Well (retrospective)
* Frontend and backend code are now fully functioning
* All modules from backend are appropriately wired to their frontend counterpart
* Frontend checks off most of the WCAG criterions

### What Didn't (retrospective)
* Minor changes were flagged in the website (flagged the a few (mainly AA) WCAG criterion that the website could risk failing and were fixable)
* Some unit tests required some changes as they did not test correct status codes

### Next improvement actions (retrospective)
* Finalise last-minute refinements on frontend, backend and testing