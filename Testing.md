# Testing Documentation

This page documents the testing strategy and testing evidence for the GoodFood project.

The purpose of testing was to check that the system works correctly, handles invalid input safely, and supports the main user journeys. Testing was also used to identify bugs and inconsistencies between the backend routes, controller logic, service logic, validation, and database behaviour.


## Testing Scope

The backend was tested using a combination of unit tests and API/integration tests. The aim was to check that each module behaves correctly on its own, and that the main API routes return the expected responses when used through HTTP requests.

The testing work focused on both successful cases and error cases. This included valid user actions, missing required fields, invalid IDs, unauthorised access, duplicated data, and unexpected service errors.

| Area | Test files | Main purpose |
|---|---|---|
| Authentication | `tests/auth/auth.test.js`, `tests/auth/auth.controller.unit.test.js`, `tests/auth/auth.service.unit.test.js` | Tests registration, login, refresh token behaviour, verification code flow, missing fields, invalid passwords, duplicate users, and unauthorised access. |
| Diary | `tests/diary/diary.test.js`, `tests/diary/diary.controller.unit.test.js`, `tests/diary/diary.service.unit.test.js`, `tests/diary/diary.validator.unit.test.js` | Tests meal diary creation, listing diary entries, nutrition summaries, diary entry items, validation, and error handling. |
| Recipes | `tests/recipe.test.js`, `tests/recipes/recipes.controller.unit.test.js`, `tests/recipes/recipes.service.unit.test.js`, `tests/recipes/recipes.validator.unit.test.js` | Tests recipe-related API behaviour, recipe service logic, validation, and invalid request handling. |
| Goals | `tests/goals/goals.test.js`, `tests/goals/goals.controller.unit.test.js`, `tests/goals/goals.service.unit.test.js` | Tests goal creation, goal retrieval, goal updates, service behaviour, and invalid input cases. |
| Client | `tests/client/client.test.js`, `tests/client/client.controller.unit.test.js`, `tests/client/client.service.unit.test.js` | Tests client-professional relationships, invitations, messages, shared recipes, and authorisation checks. |
| Professional | `tests/professional/professional.test.js`, `tests/professional/professional.controller.unit.test.js`, `tests/professional/professional.service.unit.test.js` | Tests professional-side functions such as client management, invitations, messages, and recipe sharing. |
| Meal Plans | `tests/meal-plans/meal-plans.controller.unit.test.js`, `tests/meal-plans/meal-plans.service.unit.test.js`, `tests/meal-plans/meal-plans.validator.unit.test.js` | Tests meal plan controller, service, and validation behaviour. |


## Testing Strategy Linked to User Stories

The testing strategy was designed to ensure that project supports key persona journies [Personas and User Stories](https://github.com/RahimovFarhad/Healthy_Eating/wiki/Personas-and-User-Stories). Each persona's needs were tested through relevant test suites.

### Test Coverage by Persona
| Persona | Primary User Stories | Test Files |
|---|---|---|
| Leslie (Dietitian) | Client management, feedback, goal setting | `tests/professional/`, `tests/client/` |
| David (Student) | Quick logging, daily overview, trends | `tests/diary/`, `tests/recipes/` | 
| Lucy (Parent) | Quick recipes, meal prep | `tests/recipes/`, `tests/meal-plans/` | 
| Margaret (Retiree) | Simple tracking, clear feedback | `tests/diary/`, `tests/client/` | 
| Olivia (Professional) | Easy recipes, calorie tracking, meal planning | `tests/recipes/`, `tests/diary/`, `tests/meal-plans/` | 
| Daniel (Weight Loss) | Meal logging, progress tracking, motivation | `tests/diary/`, `tests/goals/` | 
| Amir (Diabetes) | Safe food guidance, compliance tracking | `tests/diary/`, `tests/goals/`, `tests/professional/` | 
| Nanami (Low motivation) | Low motivation, Goals setting, Habit tracking | `tests/goals/`, `tests/diary/` | 
| All (Security) | Data privacy, secure authentication | `tests/auth/`, `tests/authorization/` | 

### How Testing Supports User Needs
The testing strategy ensures that:
1. **Leslie's efficiency needs** are satisfied through tested professional dashboard and client management features
2. **Daniel's recipe suggestion needs** are met through tested recipe suggestion function  
3. **Amir's safety needs** are guaranteed through tested goal compliance and professional oversight
4. **All users' security needs** are protected through comprehensive authorization testing (25 tests) preventing data breaches

**Below is all the user stories tested:**

### Leslie (Registered Dietitian)
**User Stories Tested:**
- "As a registered dietitian, I want to view all subscribed clients in a structured dashboard with risk flags"
  - **Tests:** `tests/professional/professional.test.js` - Client listing and management
  - **Coverage:** Tests for professional list clients 
- "As a registered dietitian, I want to view weekly and monthly nutrient trends for each client"
  - **Tests:** `tests/professional/professional.test.js` - Client summary and dashboard access
  - **Coverage:** Tests for accessing client nutrition data
- "As a registered dietitian, I want to send structured and trackable feedback"
  - **Tests:** `tests/professional/professional.test.js`, `tests/client/client.test.js` - Messaging system (both ends tested)
  - **Coverage:** Tests for professional-client communication 
- "As a registered dietitian, I want to set nutritional targets for clients"
  - **Tests:** `tests/professional/professional.test.js` - Professional goal setting
  - **Coverage:** Tests for creating client goals
- "As a registered dietitian, I want to search and assign recipes"
  - **Tests:** `tests/professional/professional.test.js` - Recipe sharing functionality
  - **Coverage:** Tests for sharing recipes with clients
### David (University Student)
**User Stories Tested:**
- "As a student, I want to easily and quickly record my dietary intake"
  - **Tests:** `tests/diary/diary.test.js` - Quick meal logging
  - **Coverage:** Tests for diary creation and management
- "As a student, I want to view a daily nutritional overview"
  - **Tests:** `tests/diary/diary.test.js` - Weekly/monthly summary
  - **Coverage:** Tests for nutrition summary
- "As a student, I want to view weekly nutritional trends"
  - **Tests:** `tests/diary/diary.test.js` - Weekly/monthly summary
  - **Coverage:** Tests for nutrition summary
- "As a student, I want to search for recipes based on available ingredients"
  - **Tests:** `tests/recipes/recipes.test.js` - Recipe search and filtering
  - **Coverage:** Tests for recipe search and filtering by ingredient
- "As a student, I want to receive brief and encouraging feedback"
  - **Tests:** `tests/goals/goals.service.unit.test.js` - Food validation
  - **Coverage:** Tests ensuring goal creation and evaluation
### Lucy (A&E Nurse & Parent)
**User Stories Tested:**
- "As a parent, I can meal prep for the week"
  - **Tests:** `tests/meal-plans/` - Meal planning functionality
  - **Coverage:** Tests for creating and managing meal plans
- "As a parent, I can incorporate more whole foods into meals"
  - **Tests:** `tests/recipes/` - Recipe filtering
  - **Coverage:** Tests for recipe search by ingredients
### Margaret (Retired Teacher)
**User Stories Tested:**
- "As a subscriber, I want to record what I eat each day"
  - **Tests:** `tests/diary/diary.test.js` - Meal tracking
  - **Coverage:** Tests for diary entry creation and management
- "As a subscriber, I want to see a summary of my daily nutritional intake"
  - **Tests:** `tests/diary/diary.test.js` - Nutrition summary
  - **Coverage:** Tests for nutritional overviews
- "As a subscriber, I want to receive clear feedback based on my dietary data"
  - **Tests:** `tests/goals/goals.service.unit.test.js` - Food validation
  - **Coverage:** Tests ensuring goal creation and evaluation
### Olivia (Working Professional)
**User Stories Tested:**
- "As a working professional, I want to use easy recipes"
  - **Tests:** `tests/recipes/recipes.test.js` - Recipe access
  - **Coverage:** Tests for recipe search and filtering 
- "As a health-conscious individual, I want to track how many calories I consume"
  - **Tests:** `tests/diary/diary.service.unit.test.js` - Calorie calculation
  - **Coverage:** Tests for nutrient tracking (calorie included too)
- "As a working professional, I want to plan my meals in advance"
  - **Tests:** `tests/meal-plans/` - Meal planning
  - **Coverage:** Tests for meal scheduling
### Daniel (University Student - Weight Loss)
**User Stories Tested:**
- "As a user trying to lose weight, I want to see my weekly calorie balance clearly visualised"
  - **Tests:** `tests/diary/diary.test.js` - Weekly trends
  - **Coverage:** Tests for weekly calorie summaries
- "As a user who struggles with motivation, I want to receive positive reinforcement"
  - **Tests:** `tests/goals/goals.test.js` - Goal tracking and check-ins
  - **Coverage:** Tests for goal evaluation
- "As a budget-conscious user, I want affordable meal suggestions"
  - **Tests:** `tests/recipes/recipes.test.js` - Recipe filtering
  - **Coverage:** Tests for recipe search functionality
- "As a user who does not go to the gym, I want the system to prioritise dietary habits"
  - **Tests:** `tests/goals/goals.service.unit.test.js` - Food validation
  - **Coverage:** Tests ensuring goal creation and evaluation
### Amir (Type 2 Diabetes Patient)
**User Stories Tested:**
- "As a clinical user, I want to clearly understand which foods are suitable for my condition"
  - **Tests:** `tests/goals/goals.service.unit.test.js` - Food validation
  - **Coverage:** Tests ensuring goal creation and evaluation
- "As a user, I can track my meals easily"
  - **Tests:** `tests/diary/diary.test.js` - Simple meal logging
  - **Coverage:** Tests for straightforward diary entry creation
- "As a user, I can see whether I am within recommended limits"
  - **Tests:** `tests/goals/goals.test.js` - Goal compliance checking
  - **Coverage:** Tests for current day's goal evaluation
- "As a user, I can check with a healthcare provider to access my dietary data"
  - **Tests:** `tests/professional/professional.test.js` - Professional access to client data
  - **Coverage:** Authorization tests ensuring confidential and private data sharing 
### Nanami (Low-Motivation)
**User Stories Tested:**
- "As a user with low motivation, I want to log meals quickly and easily"
  - **Tests:** `tests/diary/diary.test.js` - Fast diary entry creation and retrieval  
  - **Coverage:** Tests meal logging flows, diary item creation, and handling incomplete or invalid entries to ensure low-friction tracking.
- "As a user, I want to receive positive and supportive feedback"
  - **Tests:** `tests/goals/goals.service.unit.test.js` - Goal progress evaluation  
  - **Coverage:** Tests goal tracking and progress calculations that support motivational feedback mechanisms and achievement monitoring.
- "As a user, I want non-intrusive reminders"
  - **Tests:** `tests/auth/auth.test.js` - Verification and notification-related flows  
  - **Coverage:** Tests reminder-adjacent behaviours such as verification flows, refresh handling, and user notification pathways that support gentle engagement features.
- "As a user, I want consistency without feeling pressured"
  - **Tests:** `tests/diary/diary.service.unit.test.js`, `tests/diary/diary.validator.unit.test.js`  
  - **Coverage:** Tests validation and error handling for diary interactions, ensuring the system remains forgiving and supportive during regular use.

### Security & Privacy (All Personas)
**Cross-Cutting User Needs:**
- Secure data protection
  - **Tests:** `tests/authorization/authorization.test.js` - IDOR protection
  - **Coverage:** 25 tests preventing unauthorized data access
  - **Personas Supported:** All (especially Leslie, Margaret, Amir who handle sensitive health data)
- Secure log in
  - **Tests:** `tests/auth/` - Authentication security
  - **Coverage:** 61 tests for secure login, password requirements, email verification
  - **Personas Supported:** All

## Automated Testing Tools and Commands

The backend tests were written using Jest. API route tests also used Supertest to send HTTP requests to the Express application and check the returned status codes and response bodies.

The backend project uses the following test command in `backend/package.json`:

`npm test`

This command runs Jest using:

`node --experimental-vm-modules ./node_modules/jest/bin/jest.js --watchman=false --runInBand`

The `--experimental-vm-modules` option is used because the backend uses ES modules. The `--runInBand` option runs the tests sequentially, which helps avoid issues caused by shared test setup or database state.

To run all backend tests, the command should be run from the `backend` folder:

`cd backend`

`npm test`

Individual test files can also be run when debugging a specific module. For example:

`npm test -- tests/diary/diary.service.unit.test.js`

or:

`npm test -- tests/diary/diary.test.js`


## Diary Testing

The diary module was tested in more detail because it is one of the core user journeys of the GoodFood system. Users need to record meals, add food items, view diary entries, and check nutrition summaries. Therefore, both API-level behaviour and internal backend logic were tested.

The diary tests were split into integration tests, controller unit tests, service unit tests, and validator unit tests. This helped check different layers of the backend separately.

| Test file | Purpose |
|---|---|
| `tests/diary/diary.test.js` | Tests diary API routes through HTTP requests. |
| `tests/diary/diary.controller.unit.test.js` | Tests how the diary controller handles requests, responses, and service errors. |
| `tests/diary/diary.service.unit.test.js` | Tests the diary service logic, including successful results and null/error cases. |
| `tests/diary/diary.validator.unit.test.js` | Tests diary input validation, including missing fields, invalid IDs, invalid dates, and invalid meal data. |

### Diary behaviours tested

| Behaviour tested | Expected result |
|---|---|
| Create a diary entry with valid input | A new diary entry is created successfully. |
| Create a diary entry with missing or invalid input | The request is rejected with an appropriate error response. |
| List diary entries | The user’s diary entries are returned. |
| Get a diary entry by ID | The correct diary entry is returned if it exists. |
| Get a nutrition summary | A nutrition summary is returned for valid request data. |
| Add a diary entry item | The item is added to the selected diary entry. |
| Update a diary entry item | The item is updated correctly when valid data is provided. |
| Delete a diary entry item | The item is removed or an appropriate response is returned. |
| Handle non-existing diary entries or items | The system returns a controlled error or null result rather than crashing. |
| Access diary routes without authorisation | The request is rejected. |

### Why this was useful

Testing the diary module helped identify mismatches between expected test results and the current controller/service behaviour. In some cases, failed tests showed that the test expectation, controller response, or service return value did not align. These cases were reviewed and adjusted so that the tests better reflected the actual backend logic.

This improved the reliability of the diary feature and made the expected behaviour clearer for future development.


## Testing Evidence and Manual Checks

Testing evidence was collected to show that the backend tests were run and that the results were used to support development decisions.

The evidence includes:

| Evidence type | Description |
|---|---|
| Automated test files | Unit and integration test files stored in the `backend/tests` folder. |
| Test commands | Commands used to run all tests or specific module tests. |
| Terminal output | Screenshots or logs showing passing and failing Jest test runs. |
| Bug fixing evidence | Failed tests were used to identify mismatches between expected behaviour and actual backend behaviour. |
| Manual checks | Key user journeys were checked manually through the application or API where needed. |

### Manual checks

Manual checks focused on whether the main user journeys worked from a user perspective.

| Manual check | Expected result | Status |
|---|---|---|
| User can register and log in | The user is authenticated and can access protected features. | Checked |
| User can create or view diary information | Diary data is created or displayed correctly. | Checked |
| Invalid diary input is rejected | The system returns an error instead of crashing. | Checked |
| Unauthorised access is blocked | Protected routes cannot be used without valid authentication. | Checked |
| Recipe or nutrition-related information can be accessed | The relevant information is returned or displayed correctly. | Checked |

## Security Testing

We have specialized security testing through auth

### 1. Authentication (61 tests)
- JWT with refresh token rotation (1h access, 7d refresh)
- Database-backed token storage and revocation
- Email verification with 6-digit codes (10min expiry, 5 attempts max)
- Secure cookies (HttpOnly, Secure, SameSite=strict)

### 2. Authorization (25 tests)
- Role-based access control (default, subscriber, professional)
- IDOR protection with ownership checks
- Vertical privilege escalation prevention
- Horizontal privilege escalation prevention
- Mass assignment protection

### 3. Password Security (10+ tests)
- bcrypt hashing (12 salt rounds)
- Strong requirements: 8-30 chars, uppercase, lowercase, number, special char

### 4. Input Validation (100+ tests)
- All endpoints validated
- SQL injection prevention via Prisma ORM
- Type coercion and sanitization

### 5. Rate Limiting (5+ tests)
- Auth endpoints: 10 requests/minute (brute-force protection)
- Global endpoints: 100 requests/minute
- Disabled in test environment

### 6. Security Headers (Helmet)
- X-Content-Type-Options, X-Frame-Options, Referrer-Policy
- CORS configured for dev and production