# Anticipated Failure Cases

> **Last Updated:** December 13, 2026

This page lists the failures we planned for, part of the chain by part of the chain. For each one, it says what the system does, what the user sees, and what gets written to the logs.

- **Observed** means we reproduced the case on purpose, on a local copy of the full stack with a live stream, on December 10, 2026. Two of these tests are written up in detail in [Resilience Scenarios](./scenarios.md).
- **From the code** means the behavior comes from reading the code on `dev` on December 10, 2026 (`web-fov` `74084ea`, `obs-studio-fov` `b53eead82`) and was not reproduced.

The observed cases were tested on `web-fov` `7c35132`. Later that day, PR [#219](https://github.com/Flexible-Output-View/web-fov/pull/219) moved the ingest routes from `/ffmpeg/...` to `/api/ffmpeg/...`, and put an `nginx` reverse proxy in front of the backend. That change only moved the routes, so the behaviors below are unchanged. This page uses the current routes.

On December 11, PR [#244](https://github.com/Flexible-Output-View/web-fov/pull/244) tightened the checks on incoming data. It changed two cases, A3 and A7, updated here. Every rule is in [Input Validation and Error Handling](../input_validation.md).

On December 13, [web-fov PR #259](https://github.com/Flexible-Output-View/web-fov/pull/259) gave all backend logs the same format (debt item D15). Sections 2 and 3 show the new lines, without the time that starts each line. `{...}` stands for the details that end the line, such as the stream or the request identifier.

In the other sections, log lines are copied from the test run for observed cases, and from the code for the others. Where a line shows `<...>`, the value depends on the request. To find the logs, see [Logs](./logging.md).

---

## 1. Streamer side: FOV Software

When the streamer clicks "Start Streaming", FOV Software asks the backend to register the stream, then sends the tracks to the SRT address the backend returns. The request times out after 3 seconds, so OBS never waits longer than that. FOV Software adds `/ffmpeg/register` to the server address set by the streamer. That address ends with `/api` (for example `https://yourdomain.com/api`), so the request reaches `POST /api/ffmpeg/register`.

| # | Failure | What the system does | What the streamer sees | What gets logged (OBS log) | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| S1 | No server address or no video track configured | Does not contact the backend. Streaming does not start. | OBS refuses to start streaming and shows a connection error | `FOV Service is misconfigured nbVideoTracks:0 nbAudioTracks:<n> server:<url>` (warning) | From the code |
| S2 | Server address is not a valid URL | Does not contact the backend. Streaming does not start. | Same as S1 | `FOV Service got invalid server URL: <url>/ffmpeg/register` (error) | From the code |
| S3 | Backend unreachable, or no answer within 3 seconds | Gives up after 3 seconds. Streaming does not start. No automatic retry: the streamer clicks again. | Same as S1, after at most 3 seconds. | `FOV Service error: CURL Error (<code>): <reason>` (error) | From the code |
| S4 | Backend refuses the stream: wrong stream key (401), invalid track counts (400), no free ingest port, FFmpeg without SRT support or ingest not ready in time (503) | Streaming does not start | Same as S1 | `FOV: Backend returned error [HTTP <code>]: <backend message>` (error). The backend message says why, for example `{"error":"No SRT ports available"}`. | Backend answers observed. OBS side from the code. |
| S5 | The backend answers that the stream is already registered (409) | If FOV Software still knows its SRT address, it reuses it and streaming continues. Otherwise it asks the backend to release the old session and stops. | Streaming continues. Otherwise, same as S1, and the next click works. | `FOV: Stream already registered, reusing SRT url = <url>` (warning) or `FOV: Stream already registered with no cached SRT URL; releasing stale session` (warning) | From the code |
| S6 | Backend answer is not valid JSON, has no `srtUrl`, or the address is not an SRT URL | Asks the backend to release the registration, so no port stays taken. Streaming does not start. | Same as S1 | `FOV Service invalid JSON response: <detail>` (error), `FOV Service received incomplete response: <body>` (error) or `FOV Service got invalid SRT URL: <url>` (error) | From the code |
| S7 | Streamer stops streaming or closes OBS | Sends a stop request so the backend frees the port and deletes the HLS files | Nothing special | `FOV Service deactivated` (info) then `FOV Service sending cleanup stop request to <url>` (info) and `FOV Service cleanup stop finished [HTTP 200]: <body>` (info) | From the code |

> [!NOTE]
> In S1 to S6, OBS shows its own error dialog, not a message written by FOV. We expect OBS's "Invalid Path or Connection URL" message, because the FOV service returns an empty address. We have not checked this on screen yet.

---

## 2. Ingest: backend media server

The backend checks the stream key, picks one of its 12 SRT ports (9999 to 10010), starts one FFmpeg process per stream, and only answers once FFmpeg is listening.

| # | Failure | What the system does | What the user sees | What gets logged (backend) | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| I1 | FFmpeg on the server cannot read SRT | Starts anyway, but refuses every stream with 503 and an explanation of how to install a suitable FFmpeg | Streamer: OBS error (S4). The explanation is in the OBS log. | At startup: `ERROR [ingest] SRT streaming is disabled until FFMPEG_PATH points to an SRT-enabled FFmpeg` | From the code |
| I2 | Unknown stream key | Refuses with `401 {"error":"Invalid stream key"}`, before starting anything | Streamer: OBS error (S4) | `INFO [api] POST /api/ffmpeg/register 401 {...}` | Observed |
| I3 | Invalid track counts (negative, text, missing) | Refuses with `400 {"error":"Invalid 'video tracks' parameter."}` or the same for audio | Streamer: OBS error (S4) | `INFO [api] POST /api/ffmpeg/register 400 {...}` | Observed |
| I4 | All 12 ingest ports are taken | Refuses with `503 {"error":"No SRT ports available"}`. Running streams are not affected. | Streamer: OBS error (S4) | `ERROR [api] POST /api/ffmpeg/register 503 {...}`. The details give the stream that was refused and the number of ports in use. | Observed |
| I5 | FFmpeg does not start listening within 5 seconds | Stops that FFmpeg, frees the port, deletes the files, answers 503 | Streamer: OBS error (S4) | `ERROR [ingest] SRT listener did not become ready {"streamId":"<id>","port":<port>,"timeoutMs":5000}`, then `ERROR [api] POST /api/ffmpeg/register 503 {...}` | From the code |
| I6 | The same stream key registers twice | Refuses with 409 | Streamer: see S5 | `INFO [api] POST /api/ffmpeg/register 409 {...}` | From the code |
| I7 | The streamer disconnects, or FFmpeg stops or crashes | That stream ends: FFmpeg exits, its port and files are released. Other streams keep running. | Viewer: the image freezes and "EN DIRECT" stays on screen. No message is shown (V5). | `INFO [ingest] FFmpeg exited {"streamId":"<id>","code":<code>,"signal":<signal>,...}`. If FFmpeg crashed: `ERROR [ingest] FFmpeg exited with an error {...}`. | Observed: the stream ended and its files were deleted. Port release and isolation from other streams: from the code. |
| I8 | An FFmpeg process was killed from outside | A check every 30 seconds finds it and cleans up | Same as I7 | `WARN [ingest] Detected killed FFmpeg, cleaning up {"streamId":"<id>"}` | From the code |
| I9 | A stream is registered but never receives video | **Nothing.** The port stays taken, with no time limit (debt item D22). | Nothing, until all ports are taken (I4) | Nothing | Observed |
| I10 | The backend is stopped (deployment, `docker stop`) | Stops every FFmpeg cleanly, deletes the HLS files, exits | Viewer: see V5 | `INFO [ingest] Shutting down FFmpeg processes {"signal":"SIGTERM"}`, `INFO [ingest] Stopping stream {"streamId":"<id>"}`, `INFO [ingest] All FFmpeg processes stopped` | From the code. The same shutdown was observed in I11. |
| I11 | An unexpected error is not caught anywhere | Same clean shutdown as I10, then Docker restarts the backend | Everyone: the site and streams are down for a few seconds, and all live streams end | `ERROR [ingest] Uncaught exception {...}` with the error and its stack trace, then the I10 lines | Observed |

---

## 3. API and data

| # | Failure | What the system does | What the user sees | What gets logged (backend) | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| A1 | Request body is not valid JSON | Refuses with 400 and the parser's message | The website always sends valid JSON. Other clients (scripts, modified apps) get the error message. | `INFO [api] POST /api/auth/login 400 {...,"error":{"message":"Malformed JSON in request body"}}`, with no body and no stack trace (fixed December 12, 2026, debt item D21). Before that, the full stack trace **and the raw body, passwords included** were logged. | Observed on December 10, 2026; fixed on December 12, 2026 |
| A2 | Missing or invalid fields (username, email, password) | Refuses with 400 and one message per field | The registration form checks empty fields, the password confirmation and the password length itself. Other refusals from the server are shown together in one message above the button. | `INFO [api] POST /api/auth/register 400 {...}` | API answer observed. Form from the code. |
| A3 | Body larger than 100 KB, or 9 MB on the two routes that receive images (6 MB everywhere before PR #244) | Refuses with `413 {"error":"request entity too large"}` before reading it | The website checks image sizes itself (2, 4 or 5 MB depending on the image) and reduces them before sending, so only other clients get this error | `INFO [api] POST /api/auth/login 413 {...,"error":{"message":"request entity too large"}}` | Observed |
| A4 | Unknown stream, user or category, including injection attempts such as `1 OR 1=1` | 404 | "Not live" page or "not found" message | `INFO [api] GET /api/categories/1%20OR%201=1 404 {...}` | Observed |
| A5 | Missing, invalid or expired login token | 401 | The site logs the user out and opens the login page | `INFO [api] GET /api/users/me 401 {...}` | From the code |
| A6 | Username or email already used | `409 {"error":"Username or email already exists"}` | The registration form shows the server's message, in English: "Username or email already exists" | `INFO [api] POST /api/auth/register 409 {...}` | From the code |
| A7 | Any other server error | 500 with a generic `{"error":"Internal Server Error"}` (before PR #244, the error's own message was sent) | A generic error, or an empty section | `ERROR [api] <method> <path> 500 {...}`, on one line. The details give the error and its stack trace, but never the request body. | Observed on December 10, 2026; log format changed on December 13, 2026 |
| A8 | PostgreSQL is not reachable when the backend starts | The backend exits. Docker restarts it every few seconds until the database answers. | The site shows "no live" and "cannot connect" messages (V1, V2) | `ERROR [server] Unable to start backend {"code":"ENOTFOUND","message":"getaddrinfo ENOTFOUND fov-db",...}`, once per attempt | Observed |
| A9 | PostgreSQL stops while the backend is running | Since December 12, 2026 ([web-fov PR #258](https://github.com/Flexible-Output-View/web-fov/pull/258)): the backend stays up, routes that need the database answer `503 {"error":"Database unavailable"}`, and running streams keep playing; the pool reconnects when the database returns (debt item D19). Before that, **the backend crashed**, even for features that do not need the database, such as video playback, then behaved as A8. | Since the fix: pages that need the database show an error, the home page says "no live", and a live stream keeps playing for the people who watch it. Before: everything was down, and live streams ended. | `ERROR [db] PostgreSQL pool error {"code":"57P01","message":"terminating connection due to administrator command"}`, then one `ERROR [api]` line for each request answered 503. Before the fix: an uncaught exception, then the I10 lines. | Observed on December 10, 2026; fixed on December 12, 2026; fix observed on December 13, 2026 ([R2 replay](./scenarios.md#r2-replay--december-13-2026)) |
| A10 | Twitch returns an error (tested: our credentials are refused) | Answers 500 for top categories. Everything else works. If Twitch does not answer at all, the request has no time limit of our own. | The "Catégories populaires" section stays empty, with no message | `ERROR [api] GET /api/twitch/top-categories 500 {...}`, once. The details give the reason. | Observed |
| A11 | The HLS folder cannot be created at startup | The backend exits before listening | Everything is down | `Error: EACCES: permission denied, mkdir '/var/media/hls'`, written by Node.js itself, so not in the new format | Observed on December 10, 2026 on the development server; fixed there on December 13, 2026 (debt item D20) |

---

## 4. Viewer side: website and player

| # | Failure | What the system does | What the viewer sees | What gets logged (browser console) | Source |
| :--- | :--- | :--- | :--- | :--- | :--- |
| V1 | API unreachable, home page | Asks for the live list again every 10 seconds, and shows it as soon as the API answers | "Aucun live en cours pour le moment" and an empty "Catégories populaires" section. Nothing says that the server is down (debt item D23). | `Erreur récupération streams: <error>` | Observed |
| V2 | API unreachable, stream page | Tries 5 times, 2 seconds apart | "Erreur — Impossible de se connecter au serveur", with "Réessayer" and "Retour à l'accueil" buttons | `Erreur chargement stream: <error>` | Observed |
| V3 | The stream is not live | Tries 5 times, 2 seconds apart | "`<name>` n'est pas en live — Ce streamer ne diffuse pas actuellement.", with an "Actualiser" button | Nothing (a 404 here is expected) | From the code |
| V4 | The stream is live but its tracks never appear | The player asks again every 2 seconds, for 2 minutes | A loading screen, then "Timeout: les flux ne sont pas disponibles." | `[FOV] fetchAvailableTracks error: <status> <message>` for errors other than 404 | From the code |
| V5 | The stream stops, or the server is lost, during playback | Plays what it has buffered (about 12 seconds), then retries loading every 2 seconds. When the stream comes back, playback resumes without reloading the page. | The image freezes and "EN DIRECT" stays on screen. **No message is shown** (debt item D23). | `[FOV] [<track>] FATAL networkError: levelLoadError`, `[FOV] [<track>] Audio HLS FATAL: levelLoadError`, and one browser error per failed request | Observed |
| V6 | A track cannot be decoded (media error) | Asks hls.js to recover. If it fails again within 10 seconds, reloads that track only. | A short freeze on that track. The other tracks keep playing. | `[FOV] [<track>] FATAL mediaError: <details>` | From the code. Covered by tests, see [Regressions Caught by Tests](../docs-web/regressions.md). |
| V7 | Tracks drift apart | Moves the late track back in sync | A small jump on that track | `[FOV] [<track>] Audio hard resync: <drift>ms → <time>s` (`Hard resync` for video tracks) | Observed |
| V8 | The browser blocks autoplay with sound | Plays muted, and waits for a click | A "Son désactivé" overlay with an "Activer le son" button | `[FOV] Auto audio unlock blocked — waiting for user interaction` | Observed |
| V9 | The saved layout in the browser is corrupted | Deletes it and uses the default layout | The default layout | `[FOV] Failed to parse saved layout: <error>` | From the code. Covered by tests. |
| V10 | A chat message cannot be sent | Keeps the text in the input | The technical error message of the request, under the input | `[Chat] send error: <error>` | From the code |
| V11 | The login session expires | Logs the user out | The login page | Nothing | From the code |

What the viewer sees in V1, V2 and V5, captured while testing:

![V1: home page while the backend is down](./images/home-api-down.png)

![V2: stream page while the backend is down](./images/stream-page-api-down.png)

![V5: the player 90 seconds after the stream ended, with a frozen image and the "EN DIRECT" badge](./images/player-streamer-stopped.png)

---

## 5. Failures we stop before they reach users

Some failures are caught by the CI before a release, so users never see them:

| Failure | How we catch it | Where it is described |
| :--- | :--- | :--- |
| FOV Software no longer builds on one operating system | The fork is built for Linux, Windows and macOS on every push, and as a Flatpak on every push to `dev` and `master` | [FOV Software Continuous Integration](../docs-obs/continuous_integration.md) |
| A change breaks the chain from OBS to the API | The FOV Integration Test builds the fork, streams 4 tracks and checks the API | [Continuous Integration](../docs-web/continuous_integration.md#integration-test) |
| A page becomes inaccessible (for example contrast or missing labels) | The accessibility audit (`npm run test:a11y`) runs on every Pull Request to `main` or `dev`, and the accessibility scanner on every push to `main` | [Code Quality Measurements](../code_quality.md#accessibility) |
| Broken code or a failing test | Lint and tests on every Pull Request, and on every push that changes the code | [Broken Changes Stopped by the Pipeline](../docs-web/pipeline_catches.md) |
