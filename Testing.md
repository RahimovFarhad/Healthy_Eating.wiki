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