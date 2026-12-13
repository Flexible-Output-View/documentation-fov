# Code Review

> **Last Updated:** December 13, 2026

This page is the review guide for all FOV repositories: how we review a Pull Request, examples of reviews that changed something, two real cases where changes were requested, and templates to copy.

It completes the [Contribution Guidelines](./contributing.md#pr-requirements--review-policy), which require every Pull Request to be approved by at least one team member, tested locally, and green in CI before it is merged.

## Why “lgtm” is not enough

Most approvals on our merged Pull Requests are a bare “OK” or “lgtm”. For example, [obs-studio-fov #52](https://github.com/Flexible-Output-View/obs-studio-fov/pull/52) and [web-fov #196](https://github.com/Flexible-Output-View/web-fov/pull/196) were approved by @Slymoz with the single word “lgtm” (see [External Contribution](./external_contribution.md)).

The changes were fine, but such an approval does not say what was checked: which tests were run, which risk was considered. A useful review says it.

## Approve, request changes or refuse

| Decision | When | Effect |
| :--- | :--- | :--- |
| **Approve** | The diff was read, the tests and the CI were checked, and nothing blocking remains. | The Pull Request can be merged once the CI is green. |
| **Request changes** | The idea is good, but the code has problems that can be fixed: a bug, a security issue, a missing test. | The Pull Request stays open. The author fixes it, and the reviewer checks each point again. |
| **Refuse** (close without merging) | The change goes in the wrong direction: duplicate, out of scope, or against a project convention. | The Pull Request is closed with a written reason based on the code or the project, never a bare “no”. |

In every case:

- Nobody reviews their own Pull Request.
- A blocking point gives the file and the line, the concrete impact, and the expected fix.
- The review says what is blocking and what is minor. A minor point alone is not a reason to request changes.

## Reviewer's checklist

1. **Behaviour:** does the code do what the Pull Request says, in the error cases too?
2. **Tests:** is the new behaviour tested, and do the tests pass locally or in CI?
3. **Security:** are the inputs checked, and do error answers hide internal details?
4. **Consistency:** does it follow the conventions of the project, and does it target `dev`?
5. **Real use:** is the change really used? For example, a new health endpoint must be called by the Docker healthcheck.
6. **Documentation:** are the API table, Swagger and the affected pages updated in the same Pull Request?

## Reviewed Pull Requests

In these 6 Pull Requests, another member of the team read the diff and wrote a comment on a precise line, or a full review. All of them can be opened on GitHub.

| Pull Request | Date | Author | Reviewer | What the review said | What it changed |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [web-fov #46](https://github.com/Flexible-Output-View/web-fov/pull/46) | September 8, 2026 | @RaphxelS | @LucasLoustalot | “Attention au 1” (“watch out for the 1”), on `backend/src/index.js` | The stray character was removed before the merge ([details](#pr-46-a-stray-character)) |
| [web-fov #54](https://github.com/Flexible-Output-View/web-fov/pull/54) | September 17, 2026 | @Slymoz | @RaphxelS | “Cest quoi la différence?” (“what is the difference?”), on the SRT settings of `backend/src/mediaServer.mjs` | Nothing in the code. The question has no written answer in the Pull Request, which we should avoid: an answer helps the next reader. |
| [documentation-fov #6](https://github.com/Flexible-Output-View/documentation-fov/pull/6) | September 17, 2026 | @LucasLoustalot | @RaphxelS | “rundir”, on a wrong folder in the build instructions for macOS | The path was corrected in commit [`26eb5a3`](https://github.com/Flexible-Output-View/documentation-fov/commit/26eb5a3) |
| [documentation-fov #25](https://github.com/Flexible-Output-View/documentation-fov/pull/25) | October 1, 2026 | @Slymoz | @LucasLoustalot | “Remove this”, on an instruction of `whats_next.md` | The instruction was removed in commit [`a33a83e`](https://github.com/Flexible-Output-View/documentation-fov/commit/a33a83e) |
| [web-fov #244](https://github.com/Flexible-Output-View/web-fov/pull/244) | December 11, 2026 | @Slymoz | @LucasLoustalot | “Environment variable maybe ?”, on a fixed limit in `backend/src/streamTrackUtils.js` | The limit became the `MAX_TRACKS` setting in commit [`50733f5`](https://github.com/Flexible-Output-View/web-fov/commit/50733f5) |
| [web-fov #248](https://github.com/Flexible-Output-View/web-fov/pull/248) | December 12, 2026 | @RaphxelS | @Slymoz | 3 blocking problems, with the file, the impact and the expected fix | All fixed before the merge ([details](#pr-248-three-blocking-problems)) |

These comments are short. They were enough to fix the problem, but the reader has to guess the reason. The [checklist](#reviewers-checklist) and the [templates](#templates) are there to write more complete ones, like the review of PR #248.

## Real cases of requested changes

On December 13, 2026, we went through the 368 Pull Requests, open and closed, of `web-fov`, `obs-studio-fov` and `documentation-fov`. Two of them received a “Request changes” review. Times are in Paris time.

| Pull Request | Date | Author | Reviewer | Reason |
| :--- | :--- | :--- | :--- | :--- |
| [web-fov #46](https://github.com/Flexible-Output-View/web-fov/pull/46) | September 8, 2026 | @RaphxelS | @LucasLoustalot | A stray character left in the code |
| [web-fov #248](https://github.com/Flexible-Output-View/web-fov/pull/248) | December 12, 2026 | @RaphxelS | @Slymoz | 3 blocking problems in a new endpoint |

### PR #46: a stray character

The Pull Request deletes the old video files when the server starts. A `1` had been typed by mistake at the end of a line of `backend/src/index.js`:

```js
console.log('✅ Connected to BDD');1
```

| Time | Event |
| :--- | :--- |
| 10:17 | @LucasLoustalot requests changes, with a comment on line 43: “Attention au 1” (“watch out for the 1”) |
| 10:19 | @RaphxelS removes it in commit [`de31c4e`](https://github.com/Flexible-Output-View/web-fov/commit/de31c4e), and @LucasLoustalot approves |
| 10:20 | The Pull Request is merged into `dev` |

The code did the same thing with or without this character, so no test could see it: it was found by reading the diff. The review is very short, and the approval is a bare “OK”. PR #248 shows how we want to write them now.

### PR #248: three blocking problems

The Pull Request adds `GET /api/health`, which tells whether the database answers. The CI was green, and the reviewer agreed with the idea, but requested changes on 3 points:

| Where | Problem | Expected fix |
| :--- | :--- | :--- |
| `backend/src/routes/health.js`, line 9 | No time limit on the database query. If PostgreSQL stops answering, Docker gives up after 5 seconds, before it gets the 503. | A 2-second limit |
| `backend/src/routes/health.js`, line 12 | The error message of PostgreSQL is sent to the client, and can expose internal details. | Answer `{ok: false, db: 'down'}`, and keep the details in the server logs |
| `docker-compose.yml` | The Docker healthcheck still calls `/api`, so the new endpoint is never used and a database outage looks healthy. | Call `/api/health`, and accept only 200 |

The review also listed two smaller points: no test for the case where the database is down, and a misleading `uptime` value.

| Time | Event |
| :--- | :--- |
| 15:41 | @Slymoz requests changes |
| 15:47 | @Slymoz approves, after the fixes of commit [`fb54012`](https://github.com/Flexible-Output-View/web-fov/commit/fb54012) |
| 15:59 | The Pull Request is merged into `dev` ([`d5bca89`](https://github.com/Flexible-Output-View/web-fov/commit/d5bca89)) |

The approval goes through each point again: the time limit and its test, the 503 without internal details, the healthcheck, the missing test, the `uptime` value and the documentation. It also says which tests the reviewer ran (`health` and `index`, 5 out of 5 passed). Anyone who reads the Pull Request later can see what was wrong, what changed, and what was checked.

## Templates

### Request changes

```text
The idea is good, but I cannot approve it as it is:

- [blocking] `file:line`: problem and concrete impact.
  Expected fix: ...
- [minor] ...

What is good: ...

I will check each point again after the fixes.
```

### Approve after the fixes

```text
I checked each point of my review again in <commit>:

- [x] Point 1: how it was fixed, and the test that proves it
- [x] Point 2: ...

Tests run locally: command and result. Diff read again, CI green.

Approved.
```

### Refuse

```text
Thank you for this Pull Request. I am closing it without merging, because
[duplicate of #... / already covered by ... / against the convention ...,
with a link to the code or the page].

If the need changes to ..., a new Pull Request is welcome.
```

## Related pages

- [Contribution Guidelines](./contributing.md#pr-requirements--review-policy): the rules for Pull Requests.
- [Testing Policy](./testing_policy.md): what is tested, and when.
- [External Contribution](./external_contribution.md): the contributions we received.
