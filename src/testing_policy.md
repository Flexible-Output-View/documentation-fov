# Testing Policy

> **Last Updated:** December 13, 2026

This page explains how the FOV team tests its software: what we protect first, which kind of test goes where, what stays manual, the coverage we aim for, and the conventions every contributor follows.

To run the tests on your machine, see [Running the Tests](./docs-web/running_tests.md).

It applies to the three repositories described in the [Contribution Guidelines](./contributing.md). Most automated tests live in `web-fov`. The OBS fork (`obs-studio-fov`) is covered by the end-to-end test and static analysis (see [the OBS fork](#the-obs-fork-obs-studio-fov)).

---

## 1. Critical Path

The critical path is the set of flows whose failure makes FOV unusable. Our testing effort goes there first.

FOV has two such flows. If either one breaks, there is no live stream to watch.

### Flow A: a streamer goes live

| Step | What must work | Code |
| :--- | :--- | :--- |
| A1 | The streamer creates an account and logs in | Backend `routes/auth.js`, `utils/auth.js`, `middleware/auth.js` · Frontend `auth.service.ts`, `login`, `register`, `auth.interceptor.ts`, `auth.guard.ts` |
| A2 | The streamer gets their stream key and stream settings | Backend `routes/streamSettings.js`, `streamSettings.js`, `streamKey.js` · Frontend `stream-config` page and service |
| A3 | The OBS fork sends the isolated video and audio tracks over SRT | `obs-studio-fov`: `plugins/flexible-output-view/` |
| A4 | The backend checks the key, starts FFmpeg and writes one HLS output per track | Backend `mediaServer.mjs`, `streamTrackUtils.js` |

### Flow B: a viewer watches the stream

| Step | What must work | Code |
| :--- | :--- | :--- |
| B1 | The viewer finds the live stream | Backend `routes/streams.js` (`GET /available`) · Frontend `live-streams.service.ts` |
| B2 | The stream page loads its tracks | Backend `routes/streams.js` (`GET /:id/live`), `streamTrackUtils.js` · Frontend `stream.component.ts` |
| B3 | The player loads, buffers, syncs and plays every track, and recovers from media errors | Frontend `fov-player.component.ts` |
| B4 | The viewer moves, resizes, hides and mixes the tracks, then saves or resets the layout | Frontend `fov-player.component.ts` |

B4 is on the critical path because per-track control is the reason FOV exists. Without it, FOV is just another video player.

### Outside the critical path

The following features matter, but FOV stays usable if one of them fails: chat, follows, user profiles and search, categories, Twitch top categories, viewer counts, and the informational pages (home, discover, how it works).

### Automated tests on the critical path

Every step of both flows has automated tests. They run on every change (see [What is automated](#what-is-automated)).

| Step | Unit tests | Integration and end-to-end tests |
| :--- | :--- | :--- |
| A1 Account and login | `auth.test.js`, `auth-utils.test.js`, `auth-middleware.test.js` · `auth.service.spec.ts`, `login.component.spec.ts`, `register.component.spec.ts`, `auth.interceptor.spec.ts`, `auth.guard.spec.ts` | `postgres.integration.test.js`: registers and logs in a user against a real PostgreSQL database |
| A2 Stream key and settings | `streamSettings.test.js`, `streamKey.test.js` · `stream-config.component.spec.ts`, `stream-config.service.spec.ts` | `postgres.integration.test.js`: configures the stream, retrieves the key and rotates it · End-to-end: creates the user and stream settings, then streams with the generated key |
| A3 OBS sends the tracks | None (see [the OBS fork](#the-obs-fork-obs-studio-fov)) | End-to-end: builds the OBS fork and streams 2 video and 2 audio tracks |
| A4 Ingest and HLS output | `mediaServer.test.js`, `streamTrackUtils.test.js` | End-to-end: the backend ingests the OBS stream and exposes its 4 tracks |
| B1 Find the stream | `streams.test.js` (`GET /available`) · `live-streams.service.spec.ts` | `streamVisibility.integration.test.js`: listing with real HLS files on disk · End-to-end: the API lists the stream with its title and description |
| B2 Load the tracks | `streams.test.js` (`GET /:id/live`), `streams-utils.test.js` · `stream.component.spec.ts` | `streamVisibility.integration.test.js`: serves the real tracks by direct link |
| B3 Playback and recovery | `fov-player.component.spec.ts` (buffering, sync, hls.js error recovery) | `fov-player.component.template.spec.ts`: player rendered with its template |
| B4 Track controls and layout | `fov-player.component.spec.ts` (layout, volume, save and reset) | `fov-player.component.template.spec.ts`: DOM interactions on the player controls |

---

## 2. Test Strategy

### Which type of test for which part

| Type | What it covers | Where it applies in FOV | Tools |
| :--- | :--- | :--- | :--- |
| **Unit** | Logic in a single function, route or component, with its dependencies mocked | Backend utilities and routes (database, file system and FFmpeg mocked) · Angular services, guards, pipes and component methods | Jest + Supertest (backend) · Jasmine + Karma in Headless Chrome (frontend) |
| **Integration** | A full flow across several real parts | Backend against a real PostgreSQL database (`postgres.integration.test.js`) · Stream visibility with real HLS files on disk (`streamVisibility.integration.test.js`) · Angular components rendered with their template and DOM events (`*.template.spec.ts`) | Jest with a PostgreSQL service container · Angular `TestBed` |
| **End-to-end** | The key scenario from streamer to API: OBS streams, the web stack ingests, the API lists the stream | [FOV Integration Test](./docs-web/continuous_integration.md#integration-test): builds the OBS fork, streams 2 video and 2 audio tracks headlessly, checks that the API returns the 4 tracks with the right title and description | GitHub Actions, Docker Compose, Xvfb, Python |
| **Static analysis** | Code that does not compile, breaks the style rules or has known defect patterns | ESLint on the backend · CodeChecker (clang-tidy) and Cppcheck on the OBS fork · Commit Lint on both repositories | GitHub Actions |
| **Accessibility** | WCAG rules | Angular accessibility specs (`src/app/accessibility/`) · [Accessibility Audit](./docs-web/continuous_integration.md) of every page state (`npm run test:a11y`) · Accessibility scanner on every push to `main` | Jasmine · Playwright and axe-core · GitHub Accessibility Scanner |

The rule of thumb:

- Logic with inputs and outputs (track naming, stream key validation, visibility rules, buffer and sync decisions) gets **unit tests**.
- Anything that crosses a boundary (HTTP to database, files on disk to API response, component class to its template) gets an **integration test**.
- The one scenario that proves the product works, "a stream sent from OBS shows up on the platform with all its tracks", gets an **end-to-end test**.

### The OBS fork (`obs-studio-fov`)

The fork has no unit tests and no coverage target. FOV's changes are mostly glue between OBS's output API and libsrt. They only do something meaningful inside a running OBS that sends real media. We cover them with:

- the end-to-end test, which compiles the fork and streams from it on every push and Pull Request to `dev` and `master`;
- CodeChecker, Cppcheck and the cross-platform builds described in [OBS Continuous Integration](./docs-obs/continuous_integration.md).

If we add self-contained logic to the plugin (track mapping or parsing, for example), it gets cmocka unit tests in the fork's existing `test/` folder.

### What is automated

Every push and Pull Request runs the automated tests through GitHub Actions. See [Continuous Integration](./docs-web/continuous_integration.md) for the full list of workflows.

| Suite | Runs on |
| :--- | :--- |
| Backend unit and integration tests, coverage, ESLint | Every push touching `backend/**`, every Pull Request to `main` or `dev` |
| Angular unit, integration and accessibility specs, coverage | Every push touching `fov-angular/**`, every Pull Request to `main` or `dev` |
| Accessibility Audit (axe-core, WCAG 2.2 AA) | Every push touching `fov-angular/**`, every Pull Request to `main` or `dev` |
| End-to-end FOV Integration Test | Every push and Pull Request to `dev` or `main` on `web-fov`, and to `dev` or `master` on `obs-studio-fov` |
| Accessibility scanner | Every push to `main` |

### What stays manual, and why

| Manual check | Why it is not automated |
| :--- | :--- |
| Real playback in real browsers and devices, desktop and mobile | Decoder failures depend on the browser, the machine and the GPU. The failure behind internal issue #227 never appeared in 50 automated loads in Chrome and Firefox. Unit tests cover how we handle these errors, but not the errors themselves. |
| Perceived sync between tracks and end-to-end latency | We target less than 50 ms between tracks and about 5 s of latency. Measuring this needs real streams and real screens. We track it with the benchmarks in [Research and Development](./r&d.md). |
| Drag, resize and touch gestures on real devices | Unit tests check the layout math. Whether moving a track with a mouse or a finger feels right can only be judged by a person. |
| Configuring sources and tracks in the OBS fork's interface on Windows, macOS and Linux | The end-to-end test runs OBS headlessly with a prepared configuration. It does not go through the interface. |
| The beta scenarios S1, S2 and V1 to V7 from `web-fov/beta_test_plan.md` | They are user-level acceptance checks, judged by a person on a real stream. |
| Every Pull Request | As stated in the [Contribution Guidelines](./contributing.md#pr-requirements--review-policy), the reviewer runs the change locally before approving it. |

### Known gap

The end-to-end test stops at the API: it checks that the stream and its tracks are listed, but it does not open the stream in a browser. Playback (step B3) is covered by unit and component tests and by manual checks only. A browser step in the end-to-end test is the next addition to this strategy.

---

## 3. Coverage Targets

### Targets

| Scope | Line coverage | Branch coverage |
| :--- | :--- | :--- |
| Backend, whole codebase | **≥ 80%** | No target |
| Frontend, whole codebase | **≥ 80%** | No target |
| Critical path, backend and frontend separately | **≥ 90%** | **≥ 80%** |

### Why these numbers

- **80% overall.** Above 80%, the remaining lines are mostly logging, defensive branches and Angular wiring: covering them costs a lot and catches very little. Below 80%, whole features can go untested without anyone noticing. 80% is reachable with our current effort: the frontend has been above it since December 10, and the backend passed it on December 12 (see [the figures of that day](#december-12-2026-figures)).
- **90% on the critical path.** This is where a bug stops the product, so we spend the extra effort here first. We do not aim for 100%. Part of this code talks to browser media APIs (MediaSource, hls.js) or to FFmpeg processes. The end-to-end test and manual checks cover that part more reliably than mocks.
- **80% of branches on the critical path.** Media and ingest code is mostly error handling: decoder failures, missing tracks, network drops. Line coverage alone can hide an untested error path, and those paths caused player bugs documented in [Part 2 of Regressions Caught by Tests](./docs-web/regressions.md#part-2-bugs-found-by-hand-now-covered-by-tests).

### Current figures

Measured on December 13, 2026 on `web-fov` `dev` (`f935d8f`), with `npm run test:coverage` (backend) and `ng test --code-coverage` (frontend). **All the targets are met.**

| Scope | Lines | Branches | Target met |
| :--- | :--- | :--- | :--- |
| Backend, whole codebase | 96.6% (1535 / 1589) | 89.9% | Yes |
| Backend, critical path | 95.7% (934 / 976) | 87.8% | Yes |
| Frontend, whole codebase | 98.6% (2136 / 2166) | 89.2% | Yes |
| Frontend, critical path | 99.4% (1405 / 1413) | 88.8% | Yes |

`mediaServer.mjs` (ingest) is at 95.1% of lines. The critical path is 61% of the backend lines and 65% of the frontend lines. The suites count 389 backend tests (7 of them against a real PostgreSQL database) and 699 frontend tests.

The two measurements below are kept to show the progress.

### December 10, 2026 figures

Measured on December 10, 2026 on `web-fov` `dev` (`7c35132`), with `npm run test:coverage` (backend) and `ng test --code-coverage` (frontend).

| Scope | Lines | Branches | Target met |
| :--- | :--- | :--- | :--- |
| Backend, whole codebase | 79.5% (1058 / 1330) | 73.8% | No, 0.5 points short |
| Backend, critical path | 81.3% (755 / 929) | 73.8% | No |
| Frontend, whole codebase | 98.1% (2113 / 2155) | 87.7% | Yes |
| Frontend, critical path | 99.3% (1393 / 1403) | 88.2% | Yes |

The frontend meets all its targets since December 10, 2026. Tests added that day on `fov-player.component.ts` (hls.js wiring, synchronized start, layout and loading edge cases) raised the player from 82.1% to 99.6% of lines, with 4 uncovered lines left. Before them, on `0035f19`, the frontend was at 89.3% overall and 86.0% on the critical path.

On the backend, `mediaServer.mjs` (ingest, 71.8% of lines) held most of the missing critical-path coverage: 100 uncovered lines, mostly FFmpeg process lifecycle and SRT listener errors.

Outside the critical path, `chatSocket.js` (74 lines, 0% on December 10) was the main reason the backend sat below 80% at that date.

### December 12, 2026 figures

On December 12, 2026 the weak backend branches were covered and the global 80% targets became blocking in CI on both sides (see [How coverage is measured and checked](#how-coverage-is-measured-and-checked) below). Re-measured locally that day on `web-fov` `dev` (`7a3e96e`, `npm run test:coverage`), the backend was at:

| Scope | Lines | Branches | Target met |
| :--- | :--- | :--- | :--- |
| Backend, whole codebase | 93.1% | 87.6% | Yes |
| Backend, critical path | 90.5% | 84.8% | Yes |

`chatSocket.js` reached 100% of lines, and `mediaServer.mjs` at 84.2% of lines (298 / 354) held most of the remaining critical-path gap (100 uncovered lines in the December 10 run, 56 on December 12). The frontend was not measured again that day.

### How coverage is measured and checked

- The backend uses Jest. Coverage includes every file under `backend/src/` except `index.js` (see `jest.config.js`).
- The frontend uses Karma and `karma-coverage`. Coverage includes every file under `fov-angular/src/app/` that the specs load.
- Both reports are uploaded to [Codecov](https://codecov.io/gh/Flexible-Output-View/web-fov) with the `backend` and `frontend` flags, on every Pull Request and every push to `dev`. The badges are in the `web-fov` README.
- The critical-path figure is computed from the same reports, restricted to the files listed in [section 1](#1-critical-path). When a file joins or leaves the critical path, update both lists.
- Since December 12, 2026, the global targets are a **blocking CI check** at 80% on all four metrics (lines, branches, functions, statements): `coverageThreshold` in the backend `jest.config.js`, `check` in the frontend `karma.conf.js`, and Codecov `project` status per flag plus `patch` status in `codecov.yml`. A Pull Request that drops a codebase below 80% fails CI. The 90% / 80% critical-path figures are not wired as their own check yet: the reviewer reads them from the same Codecov report and refuses a change that lowers coverage of a critical-path file (debt item [D6](./code_quality.md#3-technical-debt-log)).

---

## 4. Team Conventions

### Where tests live

| Repository | Kind | Location and file name |
| :--- | :--- | :--- |
| `web-fov` backend | Unit | `backend/src/__tests__/<module>.test.js` (e.g. `streamTrackUtils.test.js`) |
| `web-fov` backend | Integration | `backend/src/__tests__/<flow>.integration.test.js`. Tests that need PostgreSQL only run when `RUN_INTEGRATION=1`. Locally, `npm run test:integration` starts the database with Docker. |
| `web-fov` frontend | Unit | `<file>.spec.ts` next to the file it tests (e.g. `fov-player.component.spec.ts`) |
| `web-fov` frontend | Component and template | `<component>.template.spec.ts` next to the component |
| `web-fov` frontend | Accessibility | `fov-angular/src/app/accessibility/<rule>.spec.ts` |
| `web-fov` | End-to-end | `.github/scripts/FOV/` (`integration_setup_stream.py`, `integration_test.py`) and the `fov-integration-test.yml` workflow |
| `obs-studio-fov` | Unit (when added) | cmocka tests in `test/` |

### How tests are named

- **`describe`** names the unit under test: the route (`'POST /login'`), the class (`'FovPlayerComponent'`) or the method (`'resetLayout'`). Nest `describe` blocks to group behaviours.
- **`test` / `it`** states the expected behaviour as a sentence in the present tense, with its condition:
  - `'returns 404 for an unknown username'`
  - `'restarts loading without resetting again when hls.js already reset the MediaSource'`
- New tests do not start with "should". Many existing tests do, and we do not rename them.
- A regression test describes the correct behaviour, not the bug. Its issue is referenced in the Pull Request and in [Regressions Caught by Tests](./docs-web/regressions.md).

### How tests are written

- **Arrange, act, assert.** Each test sets up its own data and checks one behaviour. Tests do not depend on each other or on their order.
- **Mock the boundaries, not the logic.** In backend unit tests, mock `db.js`, `fs`, FFmpeg and probing with `jest.unstable_mockModule` before importing the module under test (the backend is ES modules). In frontend tests, use `HttpTestingController` for HTTP, `fakeAsync` and `tick` for timers, and `jasmine.createSpyObj` for services and hls.js instances.
- **No real network, media or clock in unit tests.** Real PostgreSQL, real files and real streams belong in integration and end-to-end tests.
- **Silence expected logs** (`console.error` and `console.log` spies) so that real failures stand out.

### When tests are written

- **With the change.** Every Pull Request that adds or changes behaviour includes its tests, in the same Pull Request. A Pull Request without tests is only accepted when it changes no behaviour (documentation, formatting, configuration).
- **With the fix, for a bug.** Fix the bug, then write tests that validate the fix, in the same Pull Request. The tests cover the case that was broken, so they fail if the bug comes back. If the bug is on the critical path, add it to [Regressions Caught by Tests](./docs-web/regressions.md) with what broke, the test that catches it and the date.
- **Before pushing.** Run `npm test` in `backend/` or `ng test` in `fov-angular/` locally. CI must be green before review, as required by the [Contribution Guidelines](./contributing.md#pr-requirements--review-policy).
- **Commit prefix.** A commit that only adds or updates tests uses the `TEST:` prefix. Tests that come with a feature or fix go in the `ADD:`, `UPDATE:` or `FIX:` commit.
- **Critical path first.** When choosing what to test next, start with the uncovered critical-path code listed in [Current figures](#current-figures).
