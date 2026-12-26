# API Testing – Test Plan

## 1. Project Overview

This project demonstrates API testing skills using Postman, JavaScript and Newman.

The API under test is JSONPlaceholder, a free fake REST API used for testing and prototyping.

The project focuses on validating API responses, HTTP status codes, response data, JSON schemas and different test scenarios.

## 2. Testing Objectives

The main objectives are to:

- Validate REST API endpoints and HTTP methods.
- Verify HTTP status codes and response structures.
- Validate response data using JavaScript assertions.
- Test positive and negative scenarios.
- Implement request chaining using Collection Variables.
- Perform data-driven testing using external JSON data.
- Execute automated API tests through Newman.
- Integrate test execution into a GitHub Actions CI workflow.

## 3. Scope of Testing

The project covers the following operations:

| HTTP Method | Operation |
|---|---|
| GET | Retrieve users and posts |
| POST | Create a new post |
| PUT | Update an existing post |
| PATCH | Partially update a post |
| DELETE | Delete a post |

The tests cover three Postman collections:

- Positive CRUD Testing
- Negative CRUD Testing
- Advanced API Testing

## 4. Testing Approach

The testing approach includes:

- **Positive testing:** verify expected API behaviour with valid inputs.
- **Negative testing:** explore responses to invalid or unexpected inputs.
- **Response validation:** check status codes, response bodies and data types.
- **JSON Schema validation:** verify response structure.
- **Request chaining:** reuse values from previous requests through Collection Variables.
- **Data-driven testing:** execute the POST request with multiple datasets from an external JSON file.

## 5. Tools and Technologies

- Postman – API request creation and testing.
- JavaScript – automated assertions and test scripts.
- Newman – command-line execution of Postman collections.
- Newman HTML Extra Reporter – HTML test reports.
- Git and GitHub – version control and repository management.
- GitHub Actions – Continuous Integration workflow.
- JSON – request payloads, test data and API responses.

## 6. Test Data

External test data is stored in:

`test - data/post-data.json`

The data-driven test includes seven datasets covering standard values, empty fields, special characters and long text.

## 7. Execution and Reporting

Tests can be executed locally using Newman or automatically through GitHub Actions.

The project generates an HTML test report containing execution details, iterations, requests and assertion results.

## 8. Latest Execution Results

Latest successful execution:

- Iterations: 7
- Requests: 56
- Pre-request Scripts: 7
- Test Scripts: 112
- Assertions: 483
- Failed Assertions: 0
- Skipped Tests: 0
- Average Response Time: 68 ms

## 9. Limitations

JSONPlaceholder is a simulated REST API.

POST, PUT, PATCH and DELETE operations return simulated responses and do not represent persistent changes to a real database.

Therefore, the project validates API responses and client-side test assertions, rather than actual database persistence or production backend behaviour.

## 10. Future Improvements

Potential improvements include:

- Expanding API test coverage.
- Testing additional real-world APIs.
- Exploring other API automation frameworks.
- Adding further integration and regression scenarios.
