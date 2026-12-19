# API Testing & Integration Testing Portfolio

## Project Overview

This repository demonstrates practical experience in **API Testing and Integration Testing** using Postman, JavaScript and Newman.

The project focuses on validating REST API endpoints, verifying response structures, checking HTTP status codes, testing CRUD operations, implementing request chaining, validating JSON schemas and executing data-driven tests.

It was developed as part of a QA Automation portfolio to demonstrate practical API testing skills and an understanding of test design, test execution and automated test reporting.

## Technologies & Tools

- **Postman** – API testing and collection management.
- **JavaScript** – Pre-request scripts and automated assertions.
- **Newman** – Command-line execution of Postman collections.
- **Newman HTML Extra Reporter** – HTML test reports.
- **JSON Schema** – API response structure validation.
- **Node.js & npm** – Runtime environment and package management.
- **Git & GitHub** – Version control and project management.
- **JSONPlaceholder** – REST API used as the test environment.

## Project Structure

```text
api-testing-postman-portfolio/
│
├── collections/
│   ├── Positive CRUD.postman_collection.json
│   ├── Negative CRUD.postman_collection.json
│   └── Advanced API Testing.postman_collection.json
│
├── environments/
│   └── JSONPlaceholder - Environment.postman_environment.json
│
├── test-data/
│   └── post-data.json
│
├── newman/
│   └── advanced-api-test-report.html
│
├── README.md
└── .gitignore
```

## API Under Test

**API:** JSONPlaceholder

**Base URL:**

`https://jsonplaceholder.typicode.com`

JSONPlaceholder is a free fake REST API designed for testing and prototyping.

The project uses the following resources:

- `/users`
- `/posts`

The API supports GET, POST, PUT, PATCH and DELETE operations.

**Important:** JSONPlaceholder simulates write operations. POST, PUT, PATCH and DELETE responses do not represent persistent database changes. Tests validate API responses and expected behaviour, not actual database persistence.

## Test Coverage

The project is organised into three Postman collections.

### 1. Positive CRUD Testing

This collection focuses on successful API operations.

Testing includes:

- GET requests to retrieve resources.
- POST requests to create resources.
- PUT requests to update existing resources.
- PATCH requests to partially update resources.
- DELETE requests to remove resources.
- HTTP status code validation.
- Response body verification.

### 2. Negative CRUD Testing

This collection focuses on negative and invalid-input scenarios.

Testing includes:

- Requests involving invalid or non-existing resource identifiers.
- Empty or missing input values.
- Validation of API responses for negative scenarios.
- Verification of response status codes and response structures.

These tests demonstrate how to approach negative testing and edge cases. Actual server-side input validation is limited by the behaviour of the JSONPlaceholder test API.

### 3. Advanced API Testing

The Advanced API Testing collection contains eight test cases.

| Test Case | Method | Endpoint | Description |
|---|---|---|---|
| TC01 | GET | `/users` | Retrieve all users |
| TC02 | GET | `/users/{id}` | Retrieve a user by ID |
| TC03 | GET | `/posts?userId={id}` | Retrieve posts by user ID |
| TC04 | GET | `/posts?userId=999` | Retrieve posts for a non-existing user |
| TC05 | POST | `/posts` | Create a new post |
| TC06 | PUT | `/posts/{id}` | Update an existing post |
| TC07 | PATCH | `/posts/{id}` | Partially update an existing post |
| TC08 | DELETE | `/posts/{id}` | Delete an existing post |

### Advanced Testing Features

**Request Chaining**

Collection Variables are used to store values extracted from API responses and reuse them in subsequent requests.

Examples:
- Saving the first user ID from TC01.
- Reusing the user ID in TC02 and TC03.
- Saving a post ID from TC03 for subsequent operations.

**JSON Schema Validation**

JSON Schema validation is implemented to verify response structures, mandatory properties and expected data types.

Schemas are used for:
- Users array.
- Single user.
- Posts array.
- Created post.
- Updated post.
- Patched post.

**Dynamic Assertions**

JavaScript assertions validate:
- HTTP status codes.
- Response content type.
- Response time.
- JSON response validity.
- Mandatory fields.
- Expected IDs and values.
- Response structure.
- Data consistency.

**Data-Driven Testing**

TC05 uses an external JSON file (`post-data.json`) containing seven different test data sets.

The same POST request is executed with different input values.

Test scenarios include:

1. Standard positive test data.
2. Integration testing data.
3. QA automation data.
4. Empty title.
5. Empty body.
6. Special characters and accented characters.
7. Long title (250 characters).

The implementation uses:
- `pm.iterationData.get()` to retrieve external test data.
- JavaScript Pre-request Scripts to prepare the request data.
- Collection Variables to store dynamic values.
- Post-response assertions to compare actual and expected responses.

This approach separates test data from request logic and improves test reusability.

## Newman – Command-Line Test Execution

Newman is used to execute Postman collections from the command line without opening the Postman application.

### Installation

Prerequisites:
- Node.js
- npm

Install Newman globally:

```bash
npm install -g newman
```

Install the HTML Extra Reporter:

```bash
npm install -g newman-reporter-htmlextra
```

Check the installed versions:

```bash
node -v
npm -v
newman -v
```

### Execute the Advanced API Testing Collection

Run the following command from the repository root directory:

```bash
newman run "collections/Advanced API Testing.postman_collection.json" -e "environments/JSONPlaceholder - Environment.postman_environment.json" -d "test-data/post-data.json" -r cli,htmlextra --reporter-htmlextra-export "newman/advanced-api-test-report.html"
```

Command explanation:

| Command | Purpose |
|---|---|
| `newman run` | Executes a Postman collection |
| `-e` | Loads the Postman environment |
| `-d` | Loads external JSON test data |
| `-r cli,htmlextra` | Enables terminal and HTML reporting |
| `--reporter-htmlextra-export` | Defines the HTML report output path |

The generated HTML report can be opened in a web browser.

## Test Execution Results

### Advanced API Testing – Newman

The latest complete execution produced the following results:

| Metric | Result |
|---|---:|
| Iterations | 7 |
| Requests executed | 56 |
| Test scripts | 112 |
| Pre-request scripts | 7 |
| Assertions | 483 |
| Failed tests | 0 |
| Total duration | 25 seconds |
| Average response time | 314 ms |

**Execution status: All 483 assertions passed.**

The seven iterations correspond to the seven external data sets used by TC05.

The other requests in the collection were also executed during each iteration.

### Test Evidence

The HTML report is generated in:

`newman/advanced-api-test-report.html`

It provides a visual overview of the automated test execution, including request results, assertions and execution details.

## Skills Demonstrated

This project demonstrates practical knowledge of:

- REST API Testing.
- Functional Testing.
- Positive and Negative Testing.
- CRUD Operations.
- HTTP Methods and Status Codes.
- Request and Response Validation.
- JavaScript Test Scripting.
- Postman Collection Variables.
- Request Chaining.
- JSON Schema Validation.
- Data-Driven Testing.
- External JSON Test Data.
- Newman CLI.
- Automated Test Reporting.
- Test Execution and Result Analysis.

## Future Improvements

Planned improvements for this portfolio include:

- Integrating automated API tests into a CI/CD pipeline using GitHub Actions.
- Adding automated test execution on repository updates.
- Expanding API test coverage.
- Developing a separate API testing project using Python and Pytest.
- Building an end-to-end web testing project using Playwright.

## Author

QA Tester | API & Integration Testing | QA Automation

This repository is part of a practical QA portfolio focused on API testing, integration testing and test automation.
