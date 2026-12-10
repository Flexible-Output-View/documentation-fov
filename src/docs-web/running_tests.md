# Running the Tests

> **Last Updated:** December 10, 2026

This page explains how to run the automated tests of the FOV web platform (`web-fov`) on your machine: the backend (Node.js) and the frontend (Angular).

To install and run the platform itself, see the [Deployment Guide](./deploy_aio.md). To learn what is tested and why, see the [Testing Policy](../testing_policy.md).

---

## Prerequisites

| Tool | Version | Needed for |
| :--- | :--- | :--- |
| [Git](https://git-scm.com/) | Any recent version | Cloning the repository |
| [Node.js](https://nodejs.org/) and npm | Node.js 22 (22.12.0 or later, below 23) and npm 10. The repository's `.nvmrc` pins 22.23.3. | Backend and frontend tests |
| [Google Chrome](https://www.google.com/chrome/) or Chromium | Any recent version | Frontend tests, which run in headless Chrome |
| [Docker](https://docs.docker.com/engine/install/) with Docker Compose | Any recent version | Backend PostgreSQL integration tests only |

If you use [nvm](https://github.com/nvm-sh/nvm), run `nvm install` then `nvm use` at the root of the repository to get the right Node.js version.

### Get the code

```bash
git clone https://github.com/Flexible-Output-View/web-fov.git
cd web-fov
```

---

## Backend Tests

The backend tests use Jest and Supertest. Unit tests mock the database, the file system and FFmpeg, so they need no database, no `.env` file and no running server.

### Install

```bash
cd backend
npm ci
```

### Run

| Command | What it does |
| :--- | :--- |
| `npm test` | Runs all unit tests |
| `npm run test:coverage` | Runs all unit tests and writes the coverage report to `backend/coverage/`. Open `backend/coverage/lcov-report/index.html` in a browser to read it. |
| `npm test -- streams.test.js` | Runs a single test file |
| `npm run test:watch` | Re-runs the tests every time you save a file |
| `npm run test:integration` | Runs the PostgreSQL integration tests (see below) |
| `npm run lint` | Runs ESLint, as the CI does |

**Expected result** of `npm test` on `dev` (December 10, 2026):

```text
Test Suites: 1 skipped, 18 passed, 18 of 19 total
Tests:       6 skipped, 209 passed, 215 total
```

The skipped suite is the PostgreSQL integration test. It only runs with `npm run test:integration`.

### PostgreSQL integration tests

These tests run the backend against a real PostgreSQL database: they register and log in users, update profiles, follow users, and configure and rotate stream keys.

```bash
npm run test:integration
```

This command:

1. starts a temporary PostgreSQL 18 container with Docker (`docker-compose.test.yml`) on port `55432`, and loads the database schema from `fovwebdb.sql`;
2. runs the integration tests against it;
3. stops the container and deletes its data, even if a test fails.

Docker must be running. Nothing else is needed: the command sets the database connection and the `JWT_SECRET` itself.

---

## Frontend Tests

The frontend tests use Jasmine and Karma, and run in headless Chrome.

### Install

```bash
cd fov-angular
npm ci
```

### Create the environment file

The app reads its API address from `src/environments/environment.ts`. This file is not committed, and the tests do not compile without it. Create it from the example:

```bash
cp src/environments/environment.example.ts src/environments/environment.ts
```

The tests never call the API, so any address works. The CI uses:

```ts
export const environment = {
  apiUrl: 'http://localhost:4000/api'
};
```

### Run

| Command | What it does |
| :--- | :--- |
| `npx ng test --watch=false` | Runs all tests once |
| `npx ng test --watch=false --code-coverage` | Runs all tests once and writes the coverage report to `fov-angular/coverage/`. Open `fov-angular/coverage/index.html` in a browser to read it. |
| `npx ng test --watch=false --include=src/app/components/fov-player/fov-player.component.spec.ts` | Runs a single test file |
| `npm test` | Runs the tests and re-runs them every time you save a file. Stop with `Ctrl+C`. |
| `npm run test:a11y` | Builds the app and runs the accessibility audit with axe-core in Chrome (see below) |

**Expected result** of `npx ng test --watch=false` on `dev` (December 10, 2026):

```text
TOTAL: 686 SUCCESS
```

### Accessibility audit

`npm run test:a11y` opens the main pages of the app in Chrome, with a mocked API, and checks them against the WCAG rules. It looks for Chrome at `/usr/bin/google-chrome`. If Chrome is installed somewhere else, give its path:

```bash
CHROME_PATH="/path/to/chrome" npm run test:a11y
```

The report is written to `fov-angular/dist/a11y-report.json`.

---

## End-to-End Test

The end-to-end test streams from the OBS fork to the web platform and checks that the API lists the stream with its 4 tracks. It needs a compiled OBS fork, a virtual display and a virtual sound card, so we only run it in GitHub Actions, on every push and Pull Request to `dev` and `master`.

To run it by hand, follow the steps of the `.github/workflows/fov-integration-test.yml` workflow. They are described in [Continuous Integration](./continuous_integration.md#integration-test). You will also need [Building FOV Software](../docs-obs/building.md) and the [Deployment Guide](./deploy_aio.md).

---

## Troubleshooting

| Problem | Solution |
| :--- | :--- |
| `Cannot find module '../../environments/environment'` in the frontend tests | Create `src/environments/environment.ts` (see [Create the environment file](#create-the-environment-file)). |
| `No binary for ChromeHeadless browser` | Chrome is not found. Install it, or point to it: `export CHROME_BIN=/path/to/chrome`. |
| `npm WARN EBADENGINE` during `npm ci`, or tests failing for no clear reason | Check your Node.js version with `node --version`. It must be 22.12.0 or later, and below 23. |
| `npm run test:integration` fails to start the database | Check that Docker is running and that port `55432` is free. |
| A test passes locally but fails in CI | The CI runs the same commands on Node.js 22.12.0 with a clean `npm ci`. Delete `node_modules`, run `npm ci` again, and re-run the tests. |
