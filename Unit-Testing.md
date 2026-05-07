# Unit Testing

Unit testing was used to check individual backend functions and layers in isolation. Instead of testing the whole user journey through HTTP requests, unit tests focused on smaller parts of the backend, such as controllers, services, and validators.

This helped the team identify whether problems came from request handling, business logic, validation logic, or mocked database/service behaviour.


## Purpose of Unit Testing

The purpose of unit testing was to check smaller backend components separately before checking full API behaviour. This made debugging easier because each test focused on a specific layer of the backend.

| Purpose | Explanation |
|---|---|
| Test individual backend layers | Controllers, services, and validators were tested separately. |
| Check successful and failed cases | Tests included both valid input and invalid or missing input. |
| Improve debugging | When a test failed, it was easier to identify which layer caused the problem. |
| Support refactoring | Unit tests helped check that changes did not break existing behaviour. |
| Improve reliability | Expected behaviours were made clearer for future development. |

## Unit Test Areas

| Area | Unit test files | What was tested |
|---|---|---|
| Authentication | `tests/auth/auth.controller.unit.test.js`, `tests/auth/auth.service.unit.test.js` | Registration, login, refresh token behaviour, verification code flow, duplicate users, invalid passwords, and missing fields. |
| Diary | `tests/diary/diary.controller.unit.test.js`, `tests/diary/diary.service.unit.test.js`, `tests/diary/diary.validator.unit.test.js` | Diary controller responses, service logic, diary entry handling, nutrition summaries, entry items, and validation rules. |
| Recipes | `tests/recipes/recipes.controller.unit.test.js`, `tests/recipes/recipes.service.unit.test.js`, `tests/recipes/recipes.validator.unit.test.js` | Recipe controller behaviour, service responses, and validation of recipe-related requests. |
| Goals | `tests/goals/goals.controller.unit.test.js`, `tests/goals/goals.service.unit.test.js` | Goal creation, goal retrieval, goal updates, and service-level error cases. |
| Client | `tests/client/client.controller.unit.test.js`, `tests/client/client.service.unit.test.js` | Client-professional relationships, invitations, messages, shared recipes, and authorisation logic. |
| Professional | `tests/professional/professional.controller.unit.test.js`, `tests/professional/professional.service.unit.test.js` | Professional-side client management, invitations, messaging, and recipe sharing. |
| Meal Plans | `tests/meal-plans/meal-plans.controller.unit.test.js`, `tests/meal-plans/meal-plans.service.unit.test.js`, `tests/meal-plans/meal-plans.validator.unit.test.js` | Meal plan controller behaviour, service logic, and validation rules. |

## Controller Unit Tests

Controller unit tests checked whether the backend controllers returned the correct status codes and response bodies. These tests used mocked service functions, so controller behaviour could be tested without depending directly on the database.

For example, controller tests checked whether the system returned successful responses for valid requests, and error responses for missing data, unauthorised access, or service failures.

## Service Unit Tests

Service unit tests checked the main backend business logic. These tests focused on whether service functions returned the correct data, handled missing records correctly, and responded properly to unexpected errors.

For the diary module, service tests were useful because they helped check the logic for creating diary entries, listing entries, getting nutrition summaries, and updating or deleting diary entry items.

## Validator Unit Tests

Validator unit tests checked whether invalid data was rejected before reaching the main service logic. This included missing fields, invalid IDs, invalid dates, invalid meal types, and incorrect request body formats.

This helped reduce the risk of invalid data entering the system and made the API behaviour more predictable.

## Example Unit Test Command

A specific unit test file can be run with:

`npm test -- tests/diary/diary.service.unit.test.js`

Other unit test files can be run in the same way by replacing the file path.

## Reflection on Unit Testing

Unit testing helped us separate different backend responsibilities. It made debugging easier because failed tests showed whether the issue was in the controller, service, or validation layer.

This was especially useful for the diary module, where some tests initially failed because the expected result did not match the current controller or service behaviour. Reviewing these failures helped make the backend behaviour and test expectations clearer.