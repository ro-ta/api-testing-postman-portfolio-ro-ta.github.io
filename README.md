# API Testing Portfolio – Postman & Newman

## Project Overview

This repository contains an API testing portfolio developed using Postman, JavaScript and Newman.

The project demonstrates practical API testing skills, including CRUD operations, positive and negative testing, request chaining, JSON Schema validation, dynamic assertions, data-driven testing and Continuous Integration using GitHub Actions.

The API under test is [JSONPlaceholder](https://jsonplaceholder.typicode.com/), a free fake REST API used for testing and prototyping.

## Technologies & Tools

- Postman – API testing and collection management
- JavaScript – Test scripts and dynamic assertions
- Newman – Command-line execution of Postman collections
- Newman HTML Extra Reporter – HTML test reports
- Node.js and npm – Runtime and package management
- Git and GitHub – Version control and repository management
- GitHub Actions – Continuous Integration (CI)

## Repository Structure

```text
api-testing-postman-portfolio/
│
├── .github/
│   └── workflows/
│       └── newman-tests.yml
│
├── collections/
│   ├── Positive CRUD.postman_collection.json
│   ├── Negative CRUD.postman_collection.json
│   └── Advanced API Testing.postman_collection.json
│
├── environment/
│   └── JSONPlaceholder - Environment.postman_environment.json
│
├── test - data/
│   └── post-data.json
│
├── newman/
│   ├── advanced-api-test-report.html
│   └── .gitkeep
│
├── documentation/
├── screenshots/
│
├── .gitignore
└── README.md
```

## API Under Test

JSONPlaceholder REST API.

Main endpoints used:

- GET `/users`
- GET `/users/{id}`
- GET `/posts?userId={id}`
- POST `/posts`
- PUT `/posts/{id}`
- PATCH `/posts/{id}`
- DELETE `/posts/{id}`

## Test Coverage

### 1. Positive CRUD Testing

Tests the main CRUD operations:

- GET – Retrieve resources
- POST – Create a resource
- PUT – Update a resource
- PATCH – Partially update a resource
- DELETE – Delete a resource

### 2. Negative API Testing

Tests invalid or unexpected input scenarios and verifies the API responses.

Note: JSONPlaceholder is a simulated API. Some write operations and validation scenarios do not reproduce the behaviour of a production database or backend.

### 3. Advanced API Testing

The advanced collection includes eight test cases:

| Test Case | Method | Description |
|---|---|---|
| TC01 | GET | Retrieve all users |
| TC02 | GET | Retrieve a user by ID |
| TC03 | GET | Retrieve posts by user ID |
| TC04 | GET | Retrieve posts for a non-existing user |
| TC05 | POST | Create a new post |
| TC06 | PUT | Update an existing post |
| TC07 | PATCH | Partially update an existing post |
| TC08 | DELETE | Delete an existing post |

## Advanced Testing Features

### Request Chaining

Collection Variables are used to store and reuse dynamic values, such as `userId` and `postId`, across different requests.

This allows subsequent requests to use values obtained from previous API responses.

### JSON Schema Validation

JSON Schema validation is implemented to verify the structure and data types of API responses.

### Dynamic Assertions

JavaScript assertions validate response status codes, response bodies, mandatory fields, IDs, data types and expected values.

### Data-Driven Testing

TC05 uses an external JSON file containing seven different test datasets.

The Pre-request Script retrieves the data using:

```javascript
const title = pm.iterationData.get("title");
const body = pm.iterationData.get("body");
```

The values are saved into Collection Variables and reused in the request body and response assertions.

The datasets include standard values, empty fields, special characters and long text.

## Newman – Command Line Execution

Newman is used to execute Postman collections from the command line.

Installation:

```bash
npm install -g newman
npm install -g newman-reporter-htmlextra
```

Execution from the repository root:

```bash
newman run "collections/Advanced API Testing.postman_collection.json" -e "environment/JSONPlaceholder - Environment.postman_environment.json" -d "test - data/post-data.json"
```

Generate an HTML report:

```bash
newman run "collections/Advanced API Testing.postman_collection.json" -e "environment/JSONPlaceholder - Environment.postman_environment.json" -d "test - data/post-data.json" -r cli,htmlextra --reporter-htmlextra-export "newman/advanced-api-test-report.html"
```

## Test Execution Results

The latest successful Newman execution produced the following results:

| Metric | Result |
|---|---:|
| Total Iterations | 7 |
| Total Requests | 56 |
| Test Scripts | 112 |
| Pre-request Scripts | 7 |
| Total Assertions | 483 |
| Failed Assertions | 0 |
| Skipped Tests | 0 |
| Total Duration | 5.1 seconds |
| Average Response Time | 68 ms |

**Execution Status: Successful**

## Continuous Integration – GitHub Actions

GitHub Actions is configured to automatically execute the Newman API test collection.

The workflow is triggered by:

- Push events to the main branch
- Pull requests targeting the main branch
- Manual execution through workflow_dispatch

The CI workflow performs the following steps:

1. Checks out the repository.
2. Sets up Node.js.
3. Installs Newman and the HTML reporter.
4. Executes the API test collection with the environment and external test data.
5. Generates an HTML test report.
6. Uploads the report as a downloadable GitHub Actions artifact.

The latest verified CI execution completed successfully with 483 assertions and zero failures.

## Test Reports

The repository contains the generated HTML report in the `newman/` folder.

GitHub Actions also uploads the HTML report as a downloadable artifact in ZIP format after each workflow execution.

## Skills Demonstrated

- REST API testing
- HTTP methods and status codes
- Positive and negative testing
- CRUD operations
- JavaScript test scripting
- Dynamic assertions
- JSON Schema validation
- Request chaining
- Data-driven testing
- Postman Collections and Environments
- Newman command-line execution
- HTML test reporting
- Git and GitHub
- CI/CD with GitHub Actions

## Future Improvements

- Expand API test coverage.
- Integrate additional API testing frameworks.
- Explore Python and Pytest.
- Explore UI automation with Playwright.

## Author

QA Tester | API Testing | Integration Testing | Test Automation
