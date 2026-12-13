# What's next ?

## Context

FOV is a student project developed as part of our **EIP**. Active development runs until **February 2027**. This document explains what happens after that date.

---

## 1. What we're shipping before February 2027

We have four pillars, all planned for delivery before the EIP defense:

| **Pillar**              | **Scope**                                     | **Status target** |
| :---------------------- | :-------------------------------------------- | :---------------- |
| **person — COMPTES**    | User accounts, personal space, authentication | Delivered         |
| **groups — SOCIAL**     | Follows, interactions between users           | Delivered         |
| **forum — DISCUSSION**  | Live chat between users                       | Delivered         |
| **build — MAINTENANCE** | Stability, updates, dependency management     | Delivered         |

These are the features we commit to. Anything else is out of scope.

---

## 2. After February 2027

**We will probably not maintain the project actively.**

We're students. After the EIP, we move on to jobs, internships, or other projects. We don't have a company or funding behind FOV. Any maintenance will be **best-effort**, driven by personal motivation or by new contributors.

That doesn't mean the project is dead. We're leaving it in a state where it can be forked or continued by anyone — including us, if we come back to it.

---

## 3. What we leave in the repo

- Full source code (backend, frontend and OBS fork).
- Docker Compose setup that runs the whole stack locally.
- `README.md` with the setup, and a list of [what FOV does not do](./presentation.md#what-fov-does-not-do).
- A [Security page](./docs-web/docs-backend/SECURITY.md) with our current security posture and known gaps.
- Documentation for the OBS-FOV build (install, start a stream, configure the endpoint).
- Release artifacts for Windows, macOS, and Linux.
- **Open GitHub issues** ([web-fov](https://github.com/Flexible-Output-View/web-fov/issues), [obs-studio-fov](https://github.com/Flexible-Output-View/obs-studio-fov/issues)). `good first issue` marks the ones for newcomers.
- A [technical debt log](./code_quality.md#3-technical-debt-log): each known problem, why it matters, and about how long it takes to fix.
- CI running on pull requests: builds, unit and integration tests, coverage, accessibility and an end-to-end test (see the [Testing Policy](./testing_policy.md)).

---

## 4. If you want to take over

- **Fork freely.** The license allows it.
- **Open a pull request** if you want to contribute back. Reviews are best-effort — expect weeks, not days.
- **Want to become a maintainer?** Open an issue titled `Maintainer application` with who you are, what you want to maintain, and how much time you can commit per month.

If we become unreachable and a fork becomes the de-facto upstream, we'd appreciate it if its maintainers state that clearly in their README and keep following the same security process.

---

## 5. Archiving

We are **not planning to archive**. Archiving would make the repo read-only, blocking future contributions.

We'd only consider it after **24 months of complete inactivity**, and only cleanly:

- Final commit tagged `final-archive`.
- A notice at the top of `README.md` pointing to any active fork.
- Handover notes (section 6) up to date.
- Dependency snapshot documented.

---

## 6. Honest status report for whoever picks it up

### What works well

- Multi-stream HLS playback with track synchronization (see the [measurements](./r&d-benchmarks/development%20and%20performance/index.html)).
- Layout editor (position, size, z-order, visibility, volume) with per-stream persistence.
- OBS-FOV build producing multi-track SRT streams.
- Accounts, follows, live chat and stream settings.
- Docker Compose setup, for a developer machine and for a server.
- The tests: every [coverage target](./testing_policy.md#current-figures) is met, and an end-to-end test goes from OBS to the website API.

### What is fragile

- **Security** has known gaps — see the [Security page](./docs-web/docs-backend/SECURITY.md).
- **The OBS fork is based on OBS Studio 32.0.2** (October 2025). OBS was at 33.0.3 in December 2026. We changed 34 source files of OBS, mostly in `frontend/`, so a merge will have conflicts there. Our own code is in `plugins/flexible-output-view/` and `frontend/utility/FOVSystem.*`.
- **One server, and no more than 12 streams at the same time.** The state of the live streams is in the memory of the backend, so they all stop when it restarts ([issue #112](https://github.com/Flexible-Output-View/web-fov/issues/112)).
- **Viewers are not told when something goes wrong** (debt item D23), and a registered stream that sends no video keeps its port (D22).
- **The player is one file of 2,074 lines** (D7). It is well tested, but hard to change.

### What is not in the repositories

A new maintainer has to create these again, because they belong to the team or are secret:

| What | What it is for |
| :--- | :--- |
| A server with Docker, a self-hosted GitHub Actions runner and a domain name | [fovapp.live](https://fovapp.live) is our own demo server. See [Deployment](./docs-web/docs-backend/DEPLOYMENT.md). |
| GitHub secrets `DB_PASSWORD`, `JWT_SECRET`, `TWITCH_ID`, `TWITCH_SECRET`, `DEMO_USER_PASSWORD` | The deployment workflows write them in the `.env` file. The Twitch ones are free to create on the [Twitch developer site](https://dev.twitch.tv/console). |
| GitHub variables `API_FULL_URL`, `SRT_ENDPOINT_HOSTNAME`, `JWT_EXPIRES_IN`, `DEMO_USER_NAME`, `DEMO_USER_EMAIL` | Public settings of the deployment |
| `FOV_INTEGRATION_TEST_SERVER` (variable) | Address of the server used by the end-to-end test |
| `DEPENDENCY_TRACK_URL` and `DEPENDENCY_TRACK_API_KEY` | Optional: the list of dependencies sent to Dependency-Track |

### Where to start

1. Read `README.md`, the [Security page](./docs-web/docs-backend/SECURITY.md) and the [technical debt log](./code_quality.md#3-technical-debt-log).
2. Run the stack with Docker Compose, then [run the tests](./docs-web/running_tests.md).
3. Pick a `good first issue`.
4. Run `npm audit` on both backend and frontend.
5. Save the viewer's layout in PostgreSQL. Today it is only saved in the browser, so it does not follow the account.
6. For the OBS fork, merge a newer OBS Studio, then check it with the end-to-end test.

---

## 7. TL;DR

- **Shipping before February 2027**: COMPTES, SOCIAL, DISCUSSION, MAINTENANCE.
- **Maintained after?** Probably not actively. Best-effort.
- **Archived?** No, unless 24 months of inactivity.
- **Forkable?** Yes, under the project license.
- **Documented for takeover?** Yes — this file, `README.md`, the [Security page](./docs-web/docs-backend/SECURITY.md), the [technical debt log](./code_quality.md#3-technical-debt-log) and open issues.

If you pick it up: welcome, and good luck.

---

**Document Version**: 1.1  
**Last Updated**: December 13, 2026  
**Applies from**: February 2027 (after EIP defense)
