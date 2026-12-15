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

## Project Status

In progress – API requests, automated assertions and test documentation are being developed.

## Notes

JSONPlaceholder is a simulated API. Write operations return example responses but do not permanently modify the underlying data.
