# Resilience

> **Last Updated:** December 13, 2026

This section describes how FOV behaves when something goes wrong: a bad request, a service that stops, a streamer who disconnects, a traffic peak. It records what we planned for, what we tested on purpose, and what we found.

It covers the whole chain:

- **FOV Software** (`obs-studio-fov`), which registers the stream with the backend and sends the tracks over SRT.
- **The backend** (`web-fov/backend`), which checks the stream key, runs one FFmpeg process per stream, writes the HLS tracks and serves the API.
- **The website** (`web-fov/fov-angular`), where viewers find streams and play the tracks.

## Pages

| Page | Content |
| :--- | :--- |
| [Anticipated Failure Cases](./resilience/failure_cases.md) | Every failure we planned for, with what the system does, what the user sees and what gets logged |
| [When a Dependency Goes Down](./resilience/dependency_failures.md) | Our decision for each service FOV depends on: fall over, degrade or retry |
| [Resilience Scenarios](./resilience/scenarios.md) | 2 scenarios where we broke something on purpose, with the expected and the actual result |
| [Logs](./resilience/logging.md) | Where the logs are, what they contain, how to use them during an incident, and what we still need to improve |

## Summary of what we found

We tested on December 10, 2026, on `web-fov` `dev` (`7c35132`), on a local copy of the full stack with a live stream. The reverse proxy added later that day (PR #219) moved some routes but does not change these results. Two of these tests are written up in detail as [Resilience Scenarios](./resilience/scenarios.md). The others are listed in [Anticipated Failure Cases](./resilience/failure_cases.md) as "Observed".

**What held:**

- Every malformed request was rejected with a clear error, and the backend kept running. The rules are in [Input Validation and Error Handling](./input_validation.md). The three invalid values found later (D24) now answer 404 or 400 instead of 500.
- When all 12 ingest ports were taken, new streams were refused cleanly, and the running stream was not affected.
- The player recovered by itself, without a page reload, once the backend came back.

**What did not hold.** Each problem is now a technical debt item in [Code Quality Measurements](./code_quality.md#3-technical-debt-log):

| Problem | Debt item |
| :--- | :--- |
| Losing PostgreSQL brings the whole backend down, live streams included, until the database returns | D19 |
| On the development server, the backend cannot restart after a crash | D20 |
| A password sent in a malformed request is written in clear in the logs, and one error message logs a stream key | D21 |
| A stream that is registered but never receives video keeps its ingest port, with no time limit | D22 |
| When a stream stops or the server is lost, the viewer keeps seeing "EN DIRECT" on a frozen image, with no message | D23 |

**Update — December 12, 2026:** D19 and D21 are fixed in [web-fov PR #258](https://github.com/Flexible-Output-View/web-fov/pull/258) (see the [update in Resilience Scenarios](./resilience/scenarios.md#update--december-12-2026-r1-and-r2-after-the-d19d21-fixes)). On December 13, we stopped PostgreSQL again during a live stream, with the full Docker stack: the stream never stopped ([R2 replay](./resilience/scenarios.md#r2-replay--december-13-2026)). The same day, D20 was fixed: the backend restarts by itself on the development server too ([D20 check](./resilience/scenarios.md#d20-check--december-13-2026)). D22 and D23 remain open.
