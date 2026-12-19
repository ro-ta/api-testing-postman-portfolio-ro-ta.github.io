# ro-ta.github.io

## Project Overview

This project demonstrates practical skills in REST API testing using Postman.

The goal is to design, execute and document API test scenarios, validating HTTP responses, status codes, JSON structures and expected behaviours.

The project uses [JSONPlaceholder](https://jsonplaceholder.typicode.com/), a public REST API for testing and prototyping.

## Objectives

- Test REST API endpoints using HTTP methods.
- Validate HTTP status codes.
- Verify response bodies and JSON structures.
- Test positive and negative scenarios.
- Implement automated assertions using JavaScript in Postman.
- Document test cases and execution results.

## Tools & Technologies

- Postman
- REST APIs
- HTTP / JSON
- JavaScript (Postman test scripts)
- GitHub

## Test Scope

The project will cover the following operations:

| Test ID | Scenario | HTTP Method |
|---|---|---|
| TC01 | Retrieve all users | GET |
| TC02 | Retrieve a user by ID | GET |
| TC03 | Retrieve posts for a user | GET |
| TC04 | Create a new post | POST |
| TC05 | Update an existing post | PUT |
| TC06 | Delete a post | DELETE |

## Repository Structure

```text
api-testing-postman-portfolio/
├── README.md
├── collections/
├── documentation/
└── screenshots/
```
## Advanced API Testing Suite

This collection demonstrates advanced API testing techniques using Postman and JavaScript.

### Testing Features

- Request Chaining using Collection Variables.
- JSON Schema Validation.
- Dynamic response assertions.
- Data-Driven Testing using JavaScript Pre-request Scripts.
- Positive and edge-case test data.
- CRUD operations: GET, POST, PUT, PATCH and DELETE.

### Data-Driven Testing

The POST request (TC05) uses seven different test data sets:

1. Standard positive test data.
2. Integration Testing data.
3. QA Automation data.
4. Empty title.
5. Empty body.
6. Special characters.
7. Long title (250 characters).

The same API request is executed with different input values. Dynamic assertions compare the API response against the expected test data.

### Test Execution – Postman

- Tool: Postman Collection Runner
- Collection: Advanced
- Result: **243 assertions passed**
- Failed assertions: **0**

### Test Environment

- API: JSONPlaceholder
- Base URL: `https://jsonplaceholder.typicode.com`
- Scripting language: JavaScript

**Note:** JSONPlaceholder simulates write operations. POST, PUT and PATCH responses do not represent persistent database changes. Edge-case tests verify response consistency, not actual server-side validation.
## Project Status

In progress – API requests, automated assertions and test documentation are being developed.

## Notes

JSONPlaceholder is a simulated API. Write operations return example responses but do not permanently modify the underlying data.
