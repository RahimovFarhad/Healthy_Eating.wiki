# Integration Testing

Integration testing was used to check how different backend parts worked together through API routes. Unlike unit tests, integration tests sent HTTP requests to the Express application and checked the full request-response behaviour.

These tests helped confirm that routes, middleware, controllers, services, validation, authentication, and database-related behaviour worked together as expected.


## Purpose of Integration Testing

The purpose of integration testing was to check whether different backend components worked together correctly when accessed through API routes.

| Purpose | Explanation |
|---|---|
| Test API routes | Integration tests checked whether backend endpoints responded correctly to HTTP requests. |
| Check full request-response behaviour | Tests checked status codes, response bodies, and error handling. |
| Test authentication and authorisation | Protected routes were tested to make sure unauthorised users could not access restricted features. |
| Check user journeys | Main backend user journeys, such as registering, logging in, and using diary features, were tested. |
| Identify system-level issues | Integration tests helped find problems that might not appear in isolated unit tests. |

## Integration Test Files

| Area | Integration test file | What was tested |
|---|---|---|
| Authentication | `tests/auth/auth.test.js` | Register, login, verification, missing fields, invalid credentials, duplicate users, and authentication behaviour. |
| Diary | `tests/diary/diary.test.js` | Diary API routes, diary entry creation, nutrition summary requests, protected access, and invalid request handling. |
| Goals | `tests/goals/goals.test.js` | Goal-related API routes and expected responses. |
| Client | `tests/client/client.test.js` | Client-side API routes, professional relationships, messages, invitations, shared recipes, and authorisation checks. |
| Professional | `tests/professional/professional.test.js` | Professional-side API routes, client management, invitations, messaging, and recipe sharing. |
| Recipes | `tests/recipe.test.js` | Recipe-related API behaviour and response handling. |

## How Integration Tests Worked

The integration tests used Supertest to send HTTP requests to the backend application. This allowed the tests to check the backend in a way that is closer to real frontend or user behaviour.

For example, instead of only testing a service function directly, an integration test could send a request to an API endpoint and check whether the route returned the correct status code and response body.

## Examples of Behaviours Tested

| Behaviour tested | Expected result |
|---|---|
| Register with valid details | User account is created successfully. |
| Login with valid credentials | User receives an authenticated response. |
| Access protected routes without authentication | Request is rejected. |
| Create diary entry with valid data | Diary entry is created successfully. |
| Submit invalid diary data | Request is rejected with an error response. |
| Request missing or invalid resources | System returns a controlled error response. |

## Example Integration Test Command

A specific integration test file can be run with:

`npm test -- tests/diary/diary.test.js`

All backend tests can be run from the backend folder with:

`npm test`

## Why Integration Testing Was Useful

Integration testing was useful because it checked whether different backend parts worked together correctly. This included route handling, authentication checks, validation, controller responses, and service behaviour.

It also helped identify issues where individual functions appeared correct in isolation, but the full API response did not match the expected behaviour. This made the backend more reliable and helped ensure that the final system handled both successful and error cases properly.