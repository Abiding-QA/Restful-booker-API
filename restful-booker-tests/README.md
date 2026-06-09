# Restful Booker API — Full Test Suite

A complete API test suite for [Restful Booker](https://restful-booker.herokuapp.com), built with **Jest** and **node-fetch**. Covers all endpoints with happy-path, negative, edge-case, and end-to-end tests.

[![CI](https://github.com/YOUR_USERNAME/restful-booker-tests/actions/workflows/ci.yml/badge.svg)](https://github.com/YOUR_USERNAME/restful-booker-tests/actions)

---

## Endpoints Covered

| Method | Endpoint           | Tests                                      |
|--------|--------------------|--------------------------------------------|
| GET    | `/ping`            | Health check, response time                |
| POST   | `/auth`            | Valid credentials, bad credentials, edge cases |
| GET    | `/booking`         | List all, filter by name/date              |
| GET    | `/booking/:id`     | Valid ID, invalid ID, data integrity       |
| POST   | `/booking`         | Create, required fields, boundary values   |
| PUT    | `/booking/:id`     | Full update, auth, error cases             |
| PATCH  | `/booking/:id`     | Partial update, auth, field isolation      |
| DELETE | `/booking/:id`     | Delete, auth, verify 404 after delete      |

---

## Project Structure

```
restful-booker-tests/
├── .github/
│   └── workflows/
│       └── ci.yml              # GitHub Actions — runs on push / PR / daily
├── config/
│   └── config.js               # Base URL, credentials, default payload
├── tests/
│   ├── health.test.js          # GET /ping
│   ├── auth.test.js            # POST /auth
│   ├── booking.test.js         # GET /booking, GET /booking/:id
│   ├── booking-crud.test.js    # POST, PUT, PATCH, DELETE /booking
│   └── edge-cases.test.js      # Boundary values, concurrency, E2E lifecycle
├── utils/
│   └── api.js                  # HTTP helpers (get/post/put/patch/delete + getToken)
├── .gitignore
├── package.json
└── README.md
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- npm

### Installation

```bash
git clone https://github.com/YOUR_USERNAME/restful-booker-tests.git
cd restful-booker-tests
npm install
```

### Run All Tests

```bash
npm test
```

### Run Individual Suites

```bash
npm run test:health     # Health check only
npm run test:auth       # Auth tests only
npm run test:booking    # Read (GET) tests only
npm run test:crud       # Create/Update/Delete tests only
npm run test:verbose    # All tests with detailed output
```

---

## Configuration

All config lives in `config/config.js`. You can override via environment variables:

| Variable         | Default                                    | Description         |
|------------------|--------------------------------------------|---------------------|
| `BASE_URL`       | `https://restful-booker.herokuapp.com`     | API base URL        |
| `ADMIN_USERNAME` | `admin`                                    | Auth username       |
| `ADMIN_PASSWORD` | `password123`                              | Auth password       |

**Using a `.env` file (optional):**

```bash
cp .env.example .env
# Edit .env with your values
```

---

## CI / CD

The included GitHub Actions workflow (`.github/workflows/ci.yml`) automatically runs the full test suite:

- On every `push` to `main` / `master`
- On every pull request
- Daily at 08:00 UTC (scheduled)
- Manually via `workflow_dispatch`

Tests run on **Node 18** and **Node 20** in parallel.

To enable it, just push this repo to GitHub — no extra setup required.

---

## Test Count Summary

| File                  | Tests |
|-----------------------|-------|
| health.test.js        | 2     |
| auth.test.js          | 6     |
| booking.test.js       | 9     |
| booking-crud.test.js  | 19    |
| edge-cases.test.js    | 12    |
| **Total**             | **48**|

---

## License

MIT
