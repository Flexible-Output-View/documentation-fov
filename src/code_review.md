# Code Review

This page explains how pull requests are reviewed in the FOV repositories. It
complements the [Contribution Guidelines](./contributing.md#pr-requirements--review-policy),
which require every PR to be reviewed and approved by at least one team member,
tested manually and locally, and green in CI before merging into `dev`. The full
review guide (checklist and copy-ready templates) lives in the `web-fov`
repository: [`DOCUMENTS/CODE-REVIEW.md`](https://github.com/Flexible-Output-View/web-fov/blob/dev/DOCUMENTS/CODE-REVIEW.md).

## Why “lgtm” is not enough

Until now, most approvals on merged PRs were recorded as a bare “OK” or “lgtm”.
This documentation itself contains examples: PR
[obs-studio-fov #52](https://github.com/Flexible-Output-View/obs-studio-fov/pull/52)
and PR [web-fov #196](https://github.com/Flexible-Output-View/web-fov/pull/196)
were approved by @Slymoz with the single comment `"lgtm"` — see
[External Contribution](./external_contribution.md). The changes were fine, but
a one-word approval leaves no trace of *what was checked*: which tests were run,
which risk was considered, which convention was verified.

A useful review therefore states what was verified. Approving means: the diff
was read, the relevant tests were run (locally or in CI), and no blocking issue
remains. Requesting changes means: the idea is accepted, but specific,
fixable problems must be corrected first — each one with the file and line
concerned, the concrete impact, and the expected fix. Refusing a PR (closing it
without merging) is reserved for changes going in the wrong direction, and must
also be argued on the code or project conventions, never a bare “no”.

## Case study: the first “Request changes” — PR #248 (`web-fov`)

In December 2026, a count of merged PRs since September showed 162 merged PRs,
160 of them approved, and **none** with a “Request changes” review. PR
[#248 — ADD: GET /api/health endpoint checking select 1 on database](https://github.com/Flexible-Output-View/web-fov/pull/248)
became the first documented case:

- **Author:** @RaphxelS (PR into `dev`, 2/2 CI checks green on the first commit).
- **Reviewer:** @Slymoz, a different account than the author, posted a
  **Request changes** review with three blocking points, each with
  `file:line`, impact and expected fix:
  1. `backend/src/routes/health.js:9` — the database query had no timeout, so
     it could hang past the Docker healthcheck's 5s timeout instead of
     returning a clean `503`. Expected: a 2s timeout plus a “database never
     answers” test.
  2. `backend/src/routes/health.js:12` — the `503` response leaked the raw
     Postgres error message (`err.message`) to the client, unlike the global
     error handler in `backend/src/index.js`, which returns a generic message
     in 5xx. Expected: a generic `{ok: false, db: 'down'}` body, details only
     in server logs.
  3. `docker-compose.yml` — the Docker healthcheck still targeted `/api` and
     accepted any status `< 500`, so the new endpoint would never be used and
     a database outage would still look “healthy”. Expected: probe
     `/api/health` and accept only `200`.
- **Fixes pushed** in commits `fb54012` (timeout, generic `503`, Docker probe,
  error-path tests, `uptimeSeconds`, swagger/readme documentation) and
  `7148a4e` (the code-review guide page). Targeted tests
  (`health.test.js`, `index.test.js`) were re-run locally before pushing:
  5/5 passing.
- **Outcome:** merged into `dev` on 12 December 2026
  (merge commit [`d5bca89`](https://github.com/Flexible-Output-View/web-fov/commit/d5bca89)).

## The approval that follows a “Request changes”

After the fixes, the reviewer re-checks each point by name — timeout bounded
and tested, generic `503` verified not to leak, Docker probe repointed,
documentation updated, tests re-run — and approves with that checklist in the
review text, instead of a bare “lgtm”. Only then is the PR mergeable. This
point-by-point re-verification is what turns the exchange above into a durable
record: anyone reading the PR later can see what was wrong, what changed, and
what was verified before merging.

## References

- [Contribution Guidelines — PR Requirements & Review Policy](./contributing.md#pr-requirements--review-policy)
- [Testing Policy](./testing_policy.md) — the reviewer runs the change locally before approving
- [External Contribution](./external_contribution.md) — reviewed contributions recorded here, including the “lgtm” approvals cited above
- Full checklist and templates: [`DOCUMENTS/CODE-REVIEW.md` in `web-fov`](https://github.com/Flexible-Output-View/web-fov/blob/dev/DOCUMENTS/CODE-REVIEW.md)
