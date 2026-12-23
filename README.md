
# RealWorld API Spec

## Running API Tests Locally

This repository provides API testing resources using Hurl and Bruno to help developers verify API endpoint behavior.

### Prerequisites

- A running backend API.
- The backend API should be accessible at `http://localhost:3000/api`.
- Hurl or Bruno installed, depending on the test runner you want to use.

### With Hurl

Hurl is the source of truth for the API test suite.

To run the provided Hurl collection against your backend, execute:

```bash
HOST=http://localhost:3000/api ./run-api-tests-hurl.sh
```

For more details, see [`run-api-tests-hurl.sh`](run-api-tests-hurl.sh).

### With Bruno

A Bruno collection is automatically generated from the Hurl test suite.

To run the Bruno tests, execute:

```bash
HOST=http://localhost:3000/api ./run-api-tests-bruno.sh
```

For more details, see [`run-api-tests-bruno.sh`](run-api-tests-bruno.sh).

You can also open the `bruno/` folder directly in the Bruno app to run and inspect requests interactively.

### Keeping Hurl and Bruno in Sync

The Hurl files are the source of truth. The Bruno collection is generated using:

```bash
make bruno-generate
```

To verify that the generated Bruno collection is in sync with the Hurl test suite, run:

```bash
make bruno-check
```

### API Specification

Refer to [`openapi.yml`](openapi.yml) for the API specification and endpoint definitions.

