# Acceptance Criteria Linked to Tests

This page links the main user stories and system features to acceptance criteria and related tests.

Acceptance criteria define what must be true for a feature to be considered complete. Linking them to tests helps show that the system requirements were checked through backend testing.


## Acceptance Criteria Table

The table below links the main system features and user stories to acceptance criteria and related backend tests.

| Feature / User Story | Acceptance Criteria | Related Tests |
|---|---|---|
| User registration | Given a new user provides valid registration details, when they submit the registration request, then the system should create a new account and return a successful response. | `tests/auth/auth.test.js`, `tests/auth/auth.controller.unit.test.js`, `tests/auth/auth.service.unit.test.js` |
| User login | Given a registered user provides valid login details, when they submit the login request, then the system should authenticate the user and return a successful response. | `tests/auth/auth.test.js`, `tests/auth/auth.service.unit.test.js` |
| Invalid authentication input | Given missing, invalid, or duplicated authentication details, when the request is submitted, then the system should reject the request with an appropriate error response. | `tests/auth/auth.test.js`, `tests/auth/auth.controller.unit.test.js`, `tests/auth/auth.service.unit.test.js` |
| Protected access | Given a user is not authenticated, when they try to access protected backend routes, then the system should reject the request. | `tests/auth/auth.test.js`, `tests/diary/diary.test.js`, `tests/client/client.test.js`, `tests/professional/professional.test.js` |
| Create diary entry | Given an authenticated user provides valid diary data, when they submit a diary entry request, then the system should create the diary entry successfully. | `tests/diary/diary.test.js`, `tests/diary/diary.controller.unit.test.js`, `tests/diary/diary.service.unit.test.js` |
| View diary entries | Given an authenticated user has diary records, when they request their diary entries, then the system should return the relevant diary data. | `tests/diary/diary.test.js`, `tests/diary/diary.service.unit.test.js` |
| Invalid diary input | Given diary data is missing or invalid, when the request is submitted, then the system should reject it with an appropriate error response instead of crashing. | `tests/diary/diary.validator.unit.test.js`, `tests/diary/diary.controller.unit.test.js`, `tests/diary/diary.test.js` |
| Nutrition summary | Given an authenticated user provides valid request data, when they request a nutrition summary, then the system should return the relevant nutrition summary information. | `tests/diary/diary.test.js`, `tests/diary/diary.service.unit.test.js` |
| Diary entry items | Given a user adds, updates, or deletes a diary entry item with valid data, when the request is submitted, then the system should update the diary entry item correctly. | `tests/diary/diary.controller.unit.test.js`, `tests/diary/diary.service.unit.test.js`, `tests/diary/diary.validator.unit.test.js` |
| Recipe access | Given a user requests recipe-related information, when the request is valid, then the system should return the relevant recipe data. | `tests/recipe.test.js`, `tests/recipes/recipes.controller.unit.test.js`, `tests/recipes/recipes.service.unit.test.js`, `tests/recipes/recipes.validator.unit.test.js` |
| Goals | Given a user creates, views, or updates goal information with valid data, when the request is submitted, then the system should process the goal request correctly. | `tests/goals/goals.test.js`, `tests/goals/goals.controller.unit.test.js`, `tests/goals/goals.service.unit.test.js` |
| Client-professional relationship | Given client or professional users interact through invitations, messages, or shared recipes, when valid requests are submitted, then the system should process the relationship-related actions correctly. | `tests/client/client.test.js`, `tests/client/client.controller.unit.test.js`, `tests/client/client.service.unit.test.js`, `tests/professional/professional.test.js`, `tests/professional/professional.controller.unit.test.js`, `tests/professional/professional.service.unit.test.js` |
| Meal plans | Given valid meal plan data is submitted, when the request is processed, then the system should handle the meal plan controller, service, and validation behaviour correctly. | `tests/meal-plans/meal-plans.controller.unit.test.js`, `tests/meal-plans/meal-plans.service.unit.test.js`, `tests/meal-plans/meal-plans.validator.unit.test.js` |