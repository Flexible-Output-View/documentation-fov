# Code Quality Measurements

> **Last Updated:** December 13, 2026

This page records the quality of the FOV code at three points: at the start of our quality work, and before and after the quality fixes of December 10, 2026. It also lists the rules we apply, the exceptions we chose, and the technical debt we know about.

It covers:

- **`web-fov`**: the Node.js backend and the Angular frontend.
- **`obs-studio-fov`**: only the files written by the FOV team (the `flexible-output-view` plugin and `frontend/utility/FOVSystem.*`), about 2,400 lines. The rest of the fork is upstream OBS Studio code, which we do not maintain.

Testing strategy and coverage targets are described in the [Testing Policy](./testing_policy.md).

---

## 1. Baseline, Before and After Measurements

### When and what

| | Date | `web-fov` (`dev`) | `obs-studio-fov` (`dev`) |
| :--- | :--- | :--- | :--- |
| **Baseline** | October 7, 2026, the team's first quality measurement | `4221cf1` | `856affcb8` |
| **Before fixes** | December 10, 2026, before the quality fixes | `0035f19` | `3e1ae8933` |
| **After fixes** | December 10, 2026, after the quality fixes | `7c35132`, merge of PR [#236](https://github.com/Flexible-Output-View/web-fov/pull/236) | `7d47e0025`, merge of PR [#75](https://github.com/Flexible-Output-View/obs-studio-fov/pull/75) |

We re-ran the same tools, with the same configuration, on the three versions of the code. Coverage figures for December 10 come from Codecov on the two `web-fov` commits above, and from local Karma runs (`ng test --code-coverage`) on the same commits. Earlier coverage, Dependabot and Dependency-Track figures come from the readings the team took on Codecov and GitHub at the time (October 7, November 6 and November 26, 2026).

### Where we measure

The "Before fixes" and "After fixes" measurements are taken on `dev`, the integration branch where the CI runs on every Pull Request. `main` only receives merges of `dev`, with no other change, so the figures of `dev` are those of `main` once `dev` is merged. For `web-fov`, this merge happened on December 10, 2026 (PR [#237](https://github.com/Flexible-Output-View/web-fov/pull/237)): `main` now points to the merge commit `71dec7f`, whose content is identical to `7c35132`, and Codecov reports the same coverage on both branches.

The exception is Dependabot. GitHub only runs it on the default branch (`main`), and only the administrators of the repository can see its alerts. Its last reading is 53 alerts, on November 26, 2026. Since December 10, we follow `npm audit` on `dev` instead, because anyone can run it again (see [How to reproduce the measurements](#how-to-reproduce-the-measurements)). We do not aim for zero: some updates are left out on purpose (see [Dependencies](#dependencies)).

### Results

| Measure | Tool | Baseline (Oct 7) | Before fixes (Dec 10) | After fixes (Dec 10) | Trend |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Backend lint errors / warnings | ESLint 8 | 0 / 0 | 0 / 0 | 0 / 0 | = |
| Frontend compile errors | TypeScript `strict` and Angular `strictTemplates` (`ng build`) | 0 | 0 | 0 | = |
| Frontend build warnings | `ng build` size budgets | 4 | 8 | 1 (see the note below) | ✅ |
| Initial bundle size | `ng build` | 1.13 MB | 1.25 MB | 339 kB (94 kB transferred) | ✅ |
| Accessibility violations | axe-core, WCAG 2.2 AA | Not measured (first scan on Nov 6) | 0 (94 of 94 page states pass) | 0 (94 of 94 page states pass) | ✅ |
| OBS fork static analysis findings | cppcheck 2.13 | 6 | 6 | 2 | ✅ |
| OBS fork formatting differences | clang-format 19 | 6 | 8 | 0 | ✅ |
| Vulnerable npm packages, backend | `npm audit` | 38 (2 critical, 8 high) | 39 (2 critical, 8 high) | 26 (0 critical, 0 high) | ✅ |
| Vulnerable npm packages, frontend | `npm audit` | 42 (3 critical, 13 high) | 37 (2 critical, 13 high) | 30 (1 critical, 8 high) | ✅ |
| Dependabot and vulnerability alerts on `main` | GitHub | 106 | 53 (Nov 26) | Replaced by `npm audit`, see [Where we measure](#where-we-measure) | ✅ (106 to 53) |
| Line coverage, whole `web-fov` | Codecov | 34.47% (726 / 2,106 lines) | 82.02% (2,884 / 3,516 lines) | 87.75% (3,096 / 3,528 lines) | ✅ |
| Line coverage, backend | Codecov | 70.19% | 76.75% | 76.75% | ✅ |
| Line coverage, frontend | Codecov | 14.80% | 85.28% | 94.51% | ✅ |
| Line coverage, frontend, local Karma run | `ng test --code-coverage` | — (not measured locally) | 89.31% (1,914 / 2,143 lines) | 98.05% (2,113 / 2,155 lines) | ✅ (since before fixes) |
| Line coverage, `fov-player.component.ts`, local Karma run | `ng test --code-coverage` | — (not measured locally) | 82.13% (878 / 1,069 lines) | 99.63% (1,065 / 1,069 lines) | ✅ (since before fixes) |
| Automated tests, backend | Jest | 92 tests in 14 files | 215 tests in 19 files | 215 tests in 19 files | ✅ |
| Automated tests, frontend | Jasmine and Karma | 39 tests in 4 files | 649 tests in 37 files | 686 tests in 37 files | ✅ |

The Trend column compares the baseline with the "After fixes" column.

**In short:** errors (lint and compiler) stayed at 0 at all three points. Warnings (lint, build budgets, cppcheck and clang-format) went from 16 at the baseline (0 + 4 + 6 + 6) to 22 before the fixes (0 + 8 + 6 + 8), then to 3 after them (0 + 1 + 2 + 0).

Coverage readings over time:

| Date | Coverage (whole / backend / frontend) | Dependabot alerts on `main` |
| :--- | :--- | :--- |
| October 7, 2026 | 34.47% / 70.19% / 14.80% | 106 |
| November 6, 2026 | 81.06% / 75.16% / 83.72% | 46 |
| November 26, 2026 | 81.27% / 76.75% / 84.10% | 53 |
| December 10, 2026, before fixes (`0035f19`) | 82.02% / 76.75% / 85.28% | See `npm audit` below |
| December 10, 2026, after fixes (`7c35132`) | 87.75% / 76.75% / 94.51% | See `npm audit` below |

Vulnerable packages reported by `npm audit` on `dev` since the fixes:

| Date | Backend | Frontend | Total |
| :--- | :--- | :--- | :--- |
| December 10, 2026, after fixes (`7c35132`) | 26 (0 critical, 0 high) | 30 (1 critical, 8 high) | 56 |
| December 13, 2026 (`f935d8f`) | 25 (0 critical, 0 high) | 29 (1 critical, 7 high) | 54 |

Most of them are development tools that never reach users. With `npm audit --omit=dev`, on December 13, the backend has none, and the frontend has 2 high ones (`engine.io-client` and `ws`).

[Dependency-Track](https://dependencytrack.org) was added on November 19, 2026, so it has no baseline. Its first reading, on November 26, 2026, covers the backend and frontend projects:

| Portfolio vulnerabilities | Vulnerabilities | Projects at risk | Vulnerable components | Inherited risk score |
| :--- | :--- | :--- | :--- | :--- |
| 68 | 20 | 2 | 25 | 266 |

> [!NOTE]
> All three `npm audit` columns were measured on December 10, 2026, with that day's advisory database. The baseline column therefore shows the October dependencies checked against December's known vulnerabilities, not what `npm audit` reported in October.

> [!NOTE]
> Local coverage (Karma) and Codecov figures are not directly comparable. Codecov counts a line with an untaken branch as "partial", not as covered, so its figures are lower. For example, Codecov reports 95.45% of lines for `fov-player.component.ts` after the fixes, where the local run reports 99.63%.

> [!IMPORTANT]
> Frontend build warnings went from 8 to 1 for two different reasons:
>
> - **Lazy loading removed the initial bundle warning.** This is a real code change: the initial bundle went from 1.25 MB to 339 kB.
> - **The component stylesheet budget was raised from 4 kB to 8 kB.** This removed 6 warnings without changing the code (see [Frontend: exceptions we chose](#frontend-exceptions-we-chose)).
>
> With the old 4 kB budget, 7 warnings would remain. The last warning is `fov-player.component.scss`, at 13.16 kB against the 8 kB budget (debt item [D1](#3-technical-debt-log)).

### How to reproduce the measurements

| Measure | Command |
| :--- | :--- |
| Backend lint | `cd backend && npx eslint src/ --ext .js,.mjs` |
| Frontend build | `cd fov-angular && npx ng build` |
| Accessibility | `cd fov-angular && npm run test:a11y` |
| Vulnerable packages | `npm audit --package-lock-only` in `backend/` and in `fov-angular/`. Add `--omit=dev` for production only. |
| Tests | See [Running the Tests](./docs-web/running_tests.md) |
| Frontend coverage, local | `cd fov-angular && npx ng test --watch=false --code-coverage` |
| Coverage of a commit, Codecov | `https://api.codecov.io/api/v2/github/Flexible-Output-View/repos/web-fov/commits/<full commit hash>` |
| OBS fork, static analysis | `cppcheck --enable=all --check-level=exhaustive --language=c++` with the suppressions listed in [section 2](#obs-fork-cppcheck), on the FOV `.cpp` files. Their headers are analysed through them, as in the CI. |
| Frontend formatting | `cd fov-angular && npm run format:check` |
| OBS fork, formatting | `clang-format-19 --dry-run --Werror` on the FOV files, with the fork's `.clang-format`; the CI runs `.github/scripts/FOV/check_clang_format.sh` |

### What we fixed between October 7 and December 10

- **Test coverage, 34% to 81%.** The frontend went from 4 to 37 test files and from 14.8% to 84.1% coverage, partly through external contributions (see [External Contribution](./external_contribution.md)). The backend went from 92 to 215 tests, including integration tests against a real PostgreSQL database and real HLS files.
- **Accessibility, 7 issues to 0.** The accessibility scanner opened 7 issues on its first run, on November 6:
  - [#191](https://github.com/Flexible-Output-View/web-fov/issues/191): the login button did not meet the minimum color contrast. Fixed by PR [#199](https://github.com/Flexible-Output-View/web-fov/pull/199) on November 12.
  - [#192](https://github.com/Flexible-Output-View/web-fov/issues/192): a link on the "How does it work" page could only be told apart by its color. Fixed by PR [#200](https://github.com/Flexible-Output-View/web-fov/pull/200) on November 12.
  - [#185](https://github.com/Flexible-Output-View/web-fov/issues/185) to [#189](https://github.com/Flexible-Output-View/web-fov/issues/189): a `<meta http-equiv="refresh">` tag on 5 pages of the production site. This tag has never been in the FOV source code. The same day, the scanner was switched to a local build of the app (commit `3ca3f35`), and the 5 issues were closed.

  Two accessibility specs (`color-contrast.spec.ts`, `link-in-text-block.spec.ts`), added with the fixes, now guard against the first two coming back. A full audit of 94 page states passes.
- **Dependency alerts, 106 to 53.** Dependabot updates were merged through the `bump-dependencies` branch (October 22, and PR [#182](https://github.com/Flexible-Output-View/web-fov/pull/182) on November 12). The count rose again from 46 to 53 between November 6 and November 26 because new advisories were published.
- **Lint errors blocked before merge.** ESLint stays at 0 because the CI runs it on every push and the team does not merge while it fails. For an example, see [Broken Changes Stopped by the Pipeline](./docs-web/pipeline_catches.md), where 6 ESLint errors were fixed before PR #212 was merged.
- **OBS fork formatting.** The 3 formatting differences in `integration_test.cpp` were fixed.

### What got worse, and why

Two measures were worse on `dev` on December 10, before the fixes, than at the baseline. Both were fixed the same day (see the next section).

- **Frontend build warnings, 4 to 8.** The player and profile pages gained features (layout saving, visibility labels, settings), which grew the initial bundle from 1.13 MB to 1.25 MB and pushed 4 more component stylesheets over the 4 kB budget.
- **OBS fork formatting, 6 to 8.** New code in `fov_service.hpp` and `FOVSystem.hpp` was merged unformatted, because no FOV workflow ran clang-format at the time (debt item [D9](#3-technical-debt-log), fixed on December 13, 2026).

### What we fixed on December 10

In `web-fov`, merged into `dev` by PR [#236](https://github.com/Flexible-Output-View/web-fov/pull/236) (`7c35132`):

- **`346c30f`: `npm audit fix` on the backend and the frontend.** Vulnerable packages went from 76 to 56, critical ones from 4 to 1 and high ones from 21 to 8. What remains:
  - Backend: 26 moderate vulnerabilities, almost all in development tools. 21 of them need a major update of Jest or ESLint (debt item [D5](#3-technical-debt-log)).
  - Frontend: the critical one (`piscina`) and 4 high ones (`@angular/build`, `vite`, `rollup`, `picomatch`) come through `@angular/build` (debt item [D4](#3-technical-debt-log)). 3 high ones (`socket.io-client`, `engine.io-client`, `ws`) need a manual update of `socket.io-client`. `tar` has a non-breaking fix that `npm audit fix` did not apply.
- **`a1ab4f4`: lazy loading of all routes** (`loadComponent`). The initial bundle went from 1.25 MB to 339 kB, under the 500 kB budget. A test in `app.routes.spec.ts` checks that each route loads the right component.
- **`0516220`: component stylesheet warning budget raised from 4 kB to 8 kB.** This is an exception, explained in [Frontend: exceptions we chose](#frontend-exceptions-we-chose).
- **`9f92e44`: 36 tests added on `fov-player.component.ts`.** They cover the hls.js wiring, the synchronized start, and edge cases of layout and loading. In a local Karma run:
  - lines: 82.13% to 99.63%;
  - branches: 71.32% to 88.03%;
  - functions: 80.39% to 95.10%;
  - whole frontend: 89.31% to 98.05% of lines, and the frontend critical path from 85.96% to 99.29%.

The CI on `7c35132` passes: backend tests and lint, Angular tests, accessibility audit, SBOM upload, image build, development deployment, integration test and commit lint.

In `obs-studio-fov`, merged into `dev` by PR [#75](https://github.com/Flexible-Output-View/obs-studio-fov/pull/75) (`7d47e0025`):

- **`6fd68d3b0`: clang-format 19 applied** to `fov_service.hpp` and `FOVSystem.hpp`. Formatting differences went from 8 to 0.
- **`b9501aace`: 4 of the 6 cppcheck findings fixed.** The 2 left are style suggestions (`useStlAlgorithm`, debt item [D10](#3-technical-debt-log)).
  - `explicit` on the 2 constructors of `SimpleCurlException`.
  - `message` moved into the initializer list (`curl_wrapper.hpp`).
  - `const obs_source_t *` in `FOVSystem.cpp` and `FOVSystem.hpp`.

The changed files compile with g++ and clang++ (`-fsyntax-only`). On `7d47e0025`, the CI passes the Linux build, cppcheck, CodeChecker, the Flatpak build, the integration test and the commit lint. The Windows and macOS builds pass too.

### What we fixed on December 13

- **Frontend formatting is checked in CI.** Prettier 3 is configured in `fov-angular/.prettierrc.json`, the whole `src/` tree was formatted once, and `angular-tests.yml` now runs `npm run format:check`.
- **OBS fork formatting is checked in CI.** `fov-format.yml` runs clang-format 19.1.1 on the FOV files on every push and Pull Request (debt item D9).
- **Backend logs are structured.** `backend/src/logger.js` writes ISO 8601 timestamps, levels and components; a request logger adds the request id, status and duration; FFmpeg progress is hidden at the default level (debt item D15).
- **Invalid values no longer answer 500.** Category and stream numbers too big for PostgreSQL answer 404, null characters are refused in the login, the email and the search, and an invalid `Host` header answers 400 (debt item D24).
- **Unneeded `eslint-disable` comments are gone** ([web-fov PR #261](https://github.com/Flexible-Output-View/web-fov/pull/261), debt item D13).
- **The backend documentation matches the code again** ([web-fov PR #261](https://github.com/Flexible-Output-View/web-fov/pull/261), debt item D18). The pages of `web-fov/DOCUMENTS/` were rewritten from the code and checked against a running backend. The pages of this site are now copies of them.
- **Running the project without Docker works again** ([web-fov PR #261](https://github.com/Flexible-Output-View/web-fov/pull/261)). `npm run dev` restarted the backend each time a stream wrote a file, and `npm run test:watch` crashed. The steps of the `web-fov` README were followed again from an empty folder.
- **The PostgreSQL outage test was replayed with the full Docker stack** (debt item D19). The live stream kept playing during the whole outage ([R2 replay](./resilience/scenarios.md#r2-replay--december-13-2026)).
- **The development server restarts after a crash** ([web-fov PR #261](https://github.com/Flexible-Output-View/web-fov/pull/261), debt item D20).

---

## 2. Rules

### Backend: ESLint

The backend uses ESLint 8 with `eslint:recommended` plus the rules below (`backend/.eslintrc.json`). The CI runs `npm run lint` on every push that touches `backend/**` and on every Pull Request to `main` or `dev`.

| Rule | Setting | Why |
| :--- | :--- | :--- |
| `eslint:recommended` | All rules | Catches real bugs: undefined variables, unreachable code, duplicate keys |
| `eqeqeq` | `always` | No type coercion surprises with `==` |
| `curly` | `all` | Every `if`, `else` and loop has braces, so adding a line never changes the logic by accident |
| `no-var`, `prefer-const` | error | Block scoping, and values that never change are marked as such |
| `no-unused-vars` | error | Dead variables usually mean a bug or leftover code |
| `indent` (4 spaces), `quotes` (single), `semi` (always), `comma-dangle` (never), `brace-style` (`1tbs`), `keyword-spacing`, `space-before-blocks`, `space-infix-ops`, `object-shorthand` | error | One consistent style, so diffs only show real changes |
| `linebreak-style` | `unix` | The code runs in Linux containers. Windows line endings would show up as noise in diffs. |

### Backend: exceptions we chose

| Exception | Where | Reason |
| :--- | :--- | :--- |
| `no-console` only **warns**, and allows `console.log`, `console.warn` and `console.error` | `.eslintrc.json` | `backend/src/logger.js` is now the only module that writes to the console. It needs these calls to send `INFO`/`DEBUG` to standard output and `WARN`/`ERROR` to standard error, which `docker compose logs` collects (debt item [D15](#3-technical-debt-log), fixed on December 13, 2026). |
| `no-unused-vars` ignores arguments starting with `_` | `.eslintrc.json` | Express recognizes an error handler by its 4 arguments `(err, req, res, next)`, even when `next` is not used. The `_` prefix marks these arguments as intentionally unused. |
| `// eslint-disable-next-line no-control-regex` | `backend/src/utils/validation.js`, lines 1 and 3 | These two regular expressions look for control characters on purpose, to refuse or remove them from what users send. |
| `// eslint-disable-next-line no-unused-vars` | `backend/src/__tests__/security.test.js`, line 36 | The test builds a small Express error handler, which needs its 4 arguments even when `next` is not used. |

### Frontend: TypeScript and Angular

The frontend has no linter (debt item [D2](#3-technical-debt-log)). Its quality rules come from the compiler, so any violation stops the build:

| Rule | Setting | Why |
| :--- | :--- | :--- |
| TypeScript `strict` | `true` | Null checks, no implicit `any`, strict function types |
| `noImplicitReturns`, `noFallthroughCasesInSwitch`, `noImplicitOverride`, `noPropertyAccessFromIndexSignature` | `true` | Catch missing returns, accidental `switch` fall-through, silent method overrides and typos in property names |
| Angular `strictTemplates`, `strictInjectionParameters`, `strictInputAccessModifiers` | `true` | Templates are type-checked like TypeScript code |
| Size budgets | Warning above 500 kB for the initial bundle and 8 kB per component stylesheet, error above 4 MB and 16 kB | Keep the site fast to load |
| `.editorconfig` | UTF-8, 2 spaces, single quotes in `.ts`, final newline, no trailing spaces | One style across editors |

No compiler rule is disabled, and the code contains no `@ts-ignore` or `@ts-expect-error`.

Formatting is checked separately by Prettier 3 (`fov-angular/.prettierrc.json`): single quotes, 120 columns, 2-space indentation, and the Angular parser for templates. The CI runs `npm run format:check` on every push that touches `fov-angular/**` and on every Pull Request to `main` or `dev`, and fails on any difference. Developers run `npm run format` to apply the same rules.

### Frontend: exceptions we chose

| Exception | Where | Reason |
| :--- | :--- | :--- |
| The warning budget per component stylesheet is **8 kB** instead of Angular's default 4 kB. The error budget stays at 16 kB. | `fov-angular/angular.json` | Routes are now loaded on demand, so a page's styles are only downloaded with that page. First-load time is protected by the 500 kB initial bundle budget, which is met (339 kB). This exception removed 6 build warnings without changing the code: the 6 stylesheets between 4 and 8 kB are now accepted. |

### Accessibility

The audit (`npm run test:a11y`) checks every axe rule tagged WCAG 2.0, 2.1 and 2.2, levels A and AA (`wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa`, `wcag22aa`). No rule is disabled. It covers 25 scenarios in light and dark themes, on desktop and mobile. On every push to `main`, the GitHub Accessibility Scanner also checks 5 pages of a local build with its default rules, and opens an issue for each problem it finds.

### Tests and coverage

The targets are 80% of lines over the backend and over the frontend, and 90% on the critical path. They are justified in the [Testing Policy](./testing_policy.md#3-coverage-targets).

### Dependencies

- **Dependabot** checks the backend and frontend npm dependencies every month, and opens Pull Requests into the `bump-dependencies` branch.
- **We do not merge every update, on purpose.** We want the project to stay stable, and some updates break it: the Angular 22 and ESLint 10 ones fail our CI (debt items [D4 and D5](#3-technical-debt-log)). An update is merged only when the CI passes.
- **Dependency-Track** receives a CycloneDX SBOM of each workspace whenever a `package.json` or lockfile changes, plus once a week.

### Commit messages

A commit lint runs on every push. It checks that the last 10 commit messages contain one of the allowed prefixes (`ADD`, `FIX`, `RM`, `DOCS`, `REFACT`, `TEST`, `MERGE`, `UPDATE`, `FEAT`). See the [Contribution Guidelines](./contributing.md#commit-message-format).

### OBS fork: formatting

FOV code follows the fork's `.clang-format`, inherited from OBS Studio, with clang-format 19.1.1, the version OBS Studio requires. The `FOV Formatting` workflow (`.github/workflows/fov-format.yml`) runs `.github/scripts/FOV/check_clang_format.sh` on every push and Pull Request. The script checks the 8 C/C++ files written by FOV (the `flexible-output-view` plugin and `frontend/utility/FOVSystem.*`) with `clang-format --dry-run --Werror`, and fails on any difference. The rest of the fork is upstream OBS code and is not checked.

### OBS fork: cppcheck

cppcheck runs on every push and Pull Request, after the Linux build, through `.github/scripts/FOV/run_cppcheck.sh`. It uses the build's `compile_commands.json`, enables all checks (`--enable=all --check-level=exhaustive`), and reports only on the C and C++ files changed by the last commit, outside `deps/`.

- **Blocking:** the job fails if a changed file has a finding of severity `error` or `warning`.
- **Not blocking:** style, performance and portability findings are shown as annotations by `cppcheck_publisher.sh`, but do not fail the job (debt item [D10](#3-technical-debt-log)).

The following checks are suppressed:

| Suppressed check | Reason |
| :--- | :--- |
| `missingIncludeSystem`, `missingInclude` | cppcheck analyses each file without the system, Qt and OBS headers. Without this, every file reports unresolved includes, which hides the real findings. |
| `unusedFunction` | OBS calls plugin functions through exported symbols and callback pointers (`obs_module_load`, output callbacks). cppcheck cannot see these calls and reports them as unused. |
| `preprocessorErrorDirective` | OBS headers contain `#error` branches for platforms and configurations we do not build. cppcheck evaluates them anyway. |
| `unknownMacro` | OBS and Qt code use macros defined in headers that cppcheck does not load (see the first row). On such a macro, cppcheck stops analysing the file and reports a configuration problem instead of findings. |
| `internalAstError` | An error inside cppcheck itself, when it fails to parse a construct. It says nothing about our code, and would fail the job because of a tool bug. |
| `invalidUtf8` | Reports bytes that are not valid UTF-8 in a source file. This concerns the file's encoding, not a defect in the code. |
| `unmatchedSuppression`, `checkersReport` | Messages about the analysis itself (an unused suppression, the list of active checkers), not findings in the code. |

### OBS fork: CodeChecker

CodeChecker (clang-tidy and the Clang static analyzer) runs on pushes and Pull Requests to `dev` and `master`. Its results go to the GitHub Security tab. It skips `deps/`, Qt and system headers, because that is third-party code we do not change.

---

## 3. Technical Debt Log

Costs are rough estimates in person-days for one team member.

| # | Debt | Why it matters | Why it is not fixed yet | Estimated cost |
| :--- | :--- | :--- | :--- | :--- |
| D1 | **Player stylesheet over budget**: `fov-player.component.scss` compiles to 13.16 kB against the 8 kB warning budget (1 build warning). The bundle size problem was solved on December 10 by lazy-loading the routes (initial bundle from 1.25 MB to 339 kB). The 6 stylesheets between 4 and 8 kB are accepted by the [exception](#frontend-exceptions-we-chose). | Heavier stream page, and a permanent warning makes new ones easier to miss | It stays below the 16 kB error budget, and it is only downloaded with the stream page. | About 0.5 day: split or lighten the player styles |
| D2 | **No linter on the frontend** (Angular) | Style and some bug patterns are not checked: unused imports, `any`, template best practices | The strict compiler already catches type errors. Adding `angular-eslint` will raise many issues in existing code that must then be fixed. | 1 to 2 days |
| D3 | **Vulnerable npm packages**: 54 findings on December 13 (see [Results](#results)). Most are in development tools, including the critical one. In production, the backend has none and the frontend has 2 high ones. | Known vulnerabilities in the dependency tree | Partly a choice: we keep versions that work rather than update everything and risk breaking the project (see [Dependencies](#dependencies)). `npm audit fix` was applied on December 10. Most backend findings need a major update of Jest or ESLint. The frontend ones rated high or critical now have fixes without a major update. | 0.5 day for the frontend, then D5 |
| D4 | **Angular 20 to 22 update blocked**: Dependabot PRs [#221](https://github.com/Flexible-Output-View/web-fov/pull/221) and #224 to #230 fail `npm ci` | Angular 20 stops receiving fixes. | Dependabot updates the Angular packages one at a time, which cannot install. It needs one manual `ng update` of all packages together, then a full test pass. Since December, Angular 20.3.43 fixes the known vulnerabilities without this major update (D3). | 1 to 2 days |
| D5 | **ESLint 8 is end-of-life**: the update to ESLint 10 (PR [#222](https://github.com/Flexible-Output-View/web-fov/pull/222)) fails | No more fixes for the linter | ESLint 9 and later need the new "flat" configuration format, so the configuration must be rewritten. | 0.5 day |
| D6 | **Critical-path coverage (90%) measured but not enforced**: all the targets are met since December 12. On December 13, the critical path is at 95.7% of lines on the backend (81.3% on December 10) and 99.4% on the frontend. The global 80% targets are blocking in CI since December 12 (`jest.config.js`, `karma.conf.js`, Codecov), but the 90% figure has no blocking check. | The critical path is protected today, but a drop from 95% to 85% would not fail CI | The coverage itself came first. Until the check exists, the reviewer reads the figure on Codecov. See the [Testing Policy](./testing_policy.md#current-figures). | 0.5 day |
| D7 | **`fov-player.component.ts` is 2,074 lines**: one component loads tracks, syncs them, recovers from errors, and handles layout and audio | Hard to review and to change safely | It is the heart of the product and works. Splitting it into services was risky without better test coverage first (D6). That prerequisite is now met for this file: 99.63% of its lines are covered in a local run since December 10. | 3 to 5 days |
| D8 | **3 review findings on SRT registration not addressed** (`mediaServer.mjs`, reported by CodeRabbit on PR #212): a single-word SRT host name is always replaced by `127.0.0.1`; the readiness check only verifies that the UDP port is taken, not that our FFmpeg process took it; a failed registration can delete the state of a newer registration of the same stream | Rare, but they can break stream ingest, which is on the critical path | They appear only in unusual setups (custom host names, port conflicts, two registrations at the same time) that we have not met. | 1 day |
| D9 | **OBS fork formatting not checked in CI**: **fixed on December 13, 2026**. `fov-format.yml` runs clang-format 19.1.1 on the 8 FOV C/C++ files on every push and Pull Request; 0 differences remain. | The style had drifted: 6 differences in October, 8 on December 10 before the fix. A new difference now fails the workflow. | — | Was estimated at 0.5 day |
| D10 | **cppcheck only blocks `error` and `warning` findings**: style and performance findings never fail the job, and only files changed by the last commit are checked. 2 style findings remain: `useStlAlgorithm` on the two loops of `getTrackedAudioSources` and `getTrackedVideoSources` (`FOVSystem.cpp`, lines 865 and 880). The 4 others were fixed on December 10. | Style and performance findings, like the 4 fixed on December 10, can be merged without anyone noticing | The CI also checks the upstream OBS files we change, and they carry their own style findings. Blocking on every severity would fail on code we do not own. | 0.5 day: replace the 2 loops with `std::transform`, then block every severity on FOV files only |
| D11 | **No required checks on `dev`** (`web-fov`). ✅ Fixed for `main` on December 12, 2026 ([web-fov PR #257](https://github.com/Flexible-Output-View/web-fov/pull/257)): a merge needs 1 approval and 3 green checks. | A red pipeline does not technically block a merge into `dev`. It relies on the team rule (see [Broken Changes Stopped by the Pipeline](./docs-web/pipeline_catches.md)). | The ruleset leaves `dev` out on purpose. A broken change on `dev` cannot reach `main`. | 1 hour |
| D12 | **Commit lint is loose and inconsistent**: the pattern is not anchored, so a message passes if it contains a prefix anywhere. The allowed prefixes also differ: `obs-studio-fov` refuses `FEAT`, which `web-fov` accepts. The Contribution Guidelines and the Pull Request templates now agree on `DOCS`, which passes in both. | Commit history is harder to read and filter | Low impact so far. | 1 hour |
| D13 | **4 unneeded `eslint-disable` comments**: **fixed on December 13, 2026**. The one on the error handler left with its move to `middleware/errorHandler.js` on December 12, and the 3 in the tests were removed in [web-fov PR #261](https://github.com/Flexible-Output-View/web-fov/pull/261). `eslint --report-unused-disable-directives` finds nothing. | Exceptions that hide nothing make real ones harder to spot | — | Was estimated at 15 minutes |
| D14 | **The end-to-end test does not open the stream in a browser** | Playback, the most fragile part of the product, is only covered by unit tests and manual checks | It needs a browser with real media decoding in CI. See the [Testing Policy](./testing_policy.md#known-gap). | 2 to 3 days |
| D15 | **Backend logs are not structured**: **fixed on December 13, 2026**. Every line now starts with an ISO 8601 UTC timestamp, a level and a component (`api`, `ingest`, `db`, `chat`, `server`); API lines carry a request id and duration; FFmpeg progress goes to `debug` (off by default) while its errors stay at `ERROR`; a failure is logged once (see [Logs](./resilience/logging.md)) | Incidents were slow to understand: during our [resilience tests](./resilience.md), real events were lost among the FFmpeg output | — | Was estimated at 1 day |
| D16 | **Dependency-Track only sees npm packages**: not the OS packages of the Docker images, nor `demo-publisher` | Vulnerabilities in the images (FFmpeg, Node.js, nginx) are not tracked | Needs a separate image SBOM (for example with `syft`) in the build workflow. | 1 day |
| D17 | **`web-fov` CI actions run on Node.js 20**, which GitHub has deprecated (`actions/checkout@v4`, `actions/setup-node@v4`, `actions/upload-artifact@v4`) | The workflows will break when GitHub removes Node.js 20 | GitHub currently forces them onto Node.js 24 with a warning, so nothing fails yet. | 1 hour |
| D18 | **Outdated backend documentation**: **fixed on December 13, 2026** in [web-fov PR #261](https://github.com/Flexible-Output-View/web-fov/pull/261). The pages of `web-fov` (`DOCUMENTS/`) were rewritten from the code, and the pages of this site (`docs-web/docs-backend/`) are copies of them, with a link to the original. Before that, they still presented MySQL and an early project state. | New contributors could be misled by the older copy | — | Was estimated at 0.5 day |
| D19 | ✅ **Fixed on December 12, 2026.** **The backend falls over when PostgreSQL stops while it is running**: no `pool.on('error')` handler in `backend/src/db.js`, so the closed connections crash the process | Every live stream ends, and the whole site is down, even though video playback does not need the database ([R2](./resilience/scenarios.md#r2-postgresql-stops-during-a-live-stream)) | Found during our resilience tests on December 10. Fixed in [web-fov PR #258](https://github.com/Flexible-Output-View/web-fov/pull/258): `pool.on('error')` logs the error instead of crashing, DB-backed routes and stream register/stop answer `503 Database unavailable`, and running ingest/HLS keep playing. The full Docker replay of December 13 confirms it: 46 seconds without the database, no restart, and the live stream never stopped ([R2 replay](./resilience/scenarios.md#r2-replay--december-13-2026)). | Was estimated at 0.5 day |
| D20 | ✅ **Fixed on December 13, 2026.** **The backend cannot restart on the development server**: Docker remounts the `tmpfs` HLS folder of `docker-compose.dev.yml` as read-only for the `node` user when it restarts the container | After any crash, the development server stays down until the next deployment ([R2](./resilience/scenarios.md#run-2-development-server-layout)) | Found during our resilience tests on December 10. Fixed in [web-fov PR #261](https://github.com/Flexible-Output-View/web-fov/pull/261): the `tmpfs` folder is created with `mode: 01777`. Tested on the full stack: the backend is back 5 seconds after a stop ([D20 check](./resilience/scenarios.md#d20-check--december-13-2026)). | Was estimated at 1 hour |
| D21 | ✅ **Fixed on December 12, 2026.** **Sensitive data in logs**: malformed request bodies were logged in full, passwords included, and one error message logged a stream key (`Failed to resolve stream key for stop`). The third part of this debt, internal error messages sent to clients, was fixed on December 11 (PR [#244](https://github.com/Flexible-Output-View/web-fov/pull/244)). | Passwords and stream keys readable by anyone with access to the logs. | Found during our resilience tests on December 10. The log part was fixed in [web-fov PR #258](https://github.com/Flexible-Output-View/web-fov/pull/258): the central handler (`backend/src/middleware/errorHandler.js`) logs one line without the request body, and the stop endpoint no longer logs the stream key. | Was estimated at 0.5 day |
| D22 | **A registered stream that never sends video keeps its SRT port, with no time limit** | 12 such registrations stop anyone else from streaming (case [I9](./resilience/failure_cases.md#2-ingest-backend-media-server)) | Found during our resilience tests on December 10. Until now, every registration came from OBS, which starts sending right away. | 0.5 day: release the registration if no video arrives within a time limit |
| D23 | **Viewers are not told when something goes wrong**: the player never sends the `streamEnded` event, so "a terminé sa diffusion" never appears; the player shows "EN DIRECT" on a frozen image during an outage; the home page says "no live" when the server is unreachable; degraded sections (Twitch categories) stay empty without a message | Viewers wait in front of a frozen image without knowing why (cases [V1 and V5](./resilience/failure_cases.md#4-viewer-side-website-and-player)) | Found during our resilience tests on December 10. Recovery itself works: the player resumes by itself. | 1 day |
| D24 | **Some invalid values answer 500 instead of 400 or 404**: numbers too big for the database (category and stream numbers), null characters in the login, the email or the search, and an invalid `Host` header. **Fixed on December 13, 2026**: category and stream numbers above 2147483647 answer 404 without querying the database, null characters are refused before PostgreSQL (400 for the login and the email, empty list for the search), and an invalid `Host` header answers 400. Each case has a test. | The client did not learn what was wrong, and the logs showed a server failure for a client mistake. Nothing was saved and the backend kept running ([Input Validation](./input_validation.md)). | — | Was estimated at 2 hours |

### Priorities

1. **Security first:** D3 and D4, then D5. They are known vulnerabilities and unsupported tools. (D21 was fixed on December 12, 2026, in [web-fov PR #258](https://github.com/Flexible-Output-View/web-fov/pull/258).)
2. **Critical path:** D22 and D23, found in our resilience tests, then D8 and D14. They protect stream ingest and playback. (D19 was fixed on December 12, 2026, in the same PR; D6's global thresholds became blocking the same day; only its critical-path check is left.)
3. **Cheap safeguards:** D6, D10, D11, D12 and D17 take about a day and a half in total and stop the measures from drifting again.
4. **When feature work allows:** D1, D2, D7 and D16. D7 can now start, since the player is covered by tests. D2 now only concerns the absence of a linter: formatting is checked by Prettier.

D9 (OBS formatting), D13 (ESLint comments), D15 (structured logs), D18 (backend documentation), D20 (restart on the development server) and D24 (invalid values) were fixed on December 13, 2026.
