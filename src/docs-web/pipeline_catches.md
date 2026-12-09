# Broken Changes Stopped by the Pipeline

> **Last Updated:** December 9, 2026

This page documents a real case where the [CI pipeline](./continuous_integration.md) of `web-fov` failed on a broken change, and that change did not reach `dev` until it was fixed.

## How the pipeline stops a change

The `dev` and `main` branches have **no branch protection** on GitHub: GitHub does not technically block a merge when a check fails. What stops a broken change is the team rule set in the [Contribution Guidelines](../contributing.md#pr-requirements--review-policy): a Pull Request is only merged once the CI pipeline has passed. Every check of every push to a Pull Request is visible on the Pull Request, and nobody merges while one is red.

The case below shows this rule at work. Times are in Paris time (CET).

| Change | Check that failed | Outcome |
| :--- | :--- | :--- |
| PR [#212](https://github.com/Flexible-Output-View/web-fov/pull/212), stream visibility (issue #216) | Backend Tests & Lint (ESLint), 3 times in a row, then the FOV Integration Test after the approval | Fixed on the branch, merged into `dev` once every check passed |

---

## PR #212, stream visibility

**Pull Request:** [#212 — FEAT: enhance stream visibility handling and support case-insensitive direct links](https://github.com/Flexible-Output-View/web-fov/pull/212), by @RaphxelS, into `dev`.
**Date:** November 20, 2026.

### What broke

The Pull Request added `streamVisibility.integration.test.js`, a new backend integration test. Its cleanup code used `if` / `else` statements without braces, which the backend ESLint configuration forbids (rule `curly`). The tests passed, but the code did not meet the project's standards.

### What the pipeline caught

The **Backend Tests & Lint** workflow failed at its **Run linter** step on 3 pushes in a row:

| Time | Commit | Result |
| :--- | :--- | :--- |
| 12:04 | `0b4dd15` FEAT: enhance stream visibility handling… | ❌ [Run linter](https://github.com/Flexible-Output-View/web-fov/actions/runs/44724370081) |
| 12:36 | `c658a87` FIX: enforce stream visibility in discovery and owner profiles | ❌ [Run linter](https://github.com/Flexible-Output-View/web-fov/actions/runs/44728828189) |
| 12:56 | `4d91b06` FIX: run demo publisher as an always-on compose service | ❌ [Run linter](https://github.com/Flexible-Output-View/web-fov/actions/runs/44731473184) |

Each time, ESLint reported the same 6 errors in `backend/src/__tests__/streamVisibility.integration.test.js`, lines 68 to 73:

```text
Expected { after 'if' condition
Expected { after 'else'
```

### Fix

Commit `f73efe4` ("FIX: improve cleanup logic in stream visibility tests", 14:17) added the missing braces. [Backend Tests & Lint passed](https://github.com/Flexible-Output-View/web-fov/actions/runs/44742969249), along with the other checks. @LucasLoustalot approved the Pull Request at 14:23.

### A second failure after the approval

The author then pushed two more commits to the same Pull Request. An approval does not end the checks: every new push runs the full pipeline again.

| Time | Commit | Result |
| :--- | :--- | :--- |
| 14:37 | `649840f` FEAT: add SRT listener readiness checks and UDP port binding logic | ❌ [FOV Integration Test](https://github.com/Flexible-Output-View/web-fov/actions/runs/44745987665): the web stack did not start (step **Run FOV Web Stack**) |
| 14:43 | `c6bf328` FIX: enhance SRT listener readiness checks and handle errors during stream registration | ✅ [FOV Integration Test](https://github.com/Flexible-Output-View/web-fov/actions/runs/44746851535) and all other checks, the integration test finishing at 14:55:11 |

The Pull Request was merged into `dev` at **14:55:54**, 43 seconds after the last check turned green ([merge commit `55a5b09`](https://github.com/Flexible-Output-View/web-fov/commit/55a5b09)). No commit with a failing check reached `dev`.

---

## Related pages

- [Continuous Integration](./continuous_integration.md): the workflows and their triggers.
- [Regressions Caught by Tests](./regressions.md): bugs that the tests catch if they come back.
- [Testing Policy](../testing_policy.md): what is tested, and when tests are written.
