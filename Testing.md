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