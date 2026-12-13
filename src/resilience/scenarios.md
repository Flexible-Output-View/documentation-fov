# Resilience Scenarios

> **Last Updated:** December 13, 2026

We broke FOV on purpose in 2 scenarios. For each one, we wrote down what we expected before running it, then recorded what actually happened.

| # | Scenario | Type | Result |
| :--- | :--- | :--- | :--- |
| R1 | [Malformed requests to the API and to the stream registration](#r1-malformed-input) | Malformed input | ✅ As expected, but a password ends up in the logs (fixed on December 12, 2026 — see the [update](#update--december-12-2026-r1-and-r2-after-the-d19d21-fixes)) |
| R2 | [PostgreSQL stops during a live stream](#r2-postgresql-stops-during-a-live-stream) | Service cut off | ❌ The whole backend falls over on December 10. ✅ Fixed on December 12, and confirmed on December 13: the live stream keeps playing (see the [replay](#r2-replay--december-13-2026)) |

## Test setup

- **Date:** December 10, 2026. Times are in UTC.
- **Code:** `web-fov` `dev`, commit `7c35132`. At that commit, the ingest routes were `/ffmpeg/...` and the backend answered directly on port 4000. Later that day, PR [#219](https://github.com/Flexible-Output-View/web-fov/pull/219) moved them to `/api/ffmpeg/...` and put an `nginx` reverse proxy in front, on port 4200. The results below are unchanged by this, and the commands [at the end of this page](#how-to-run-the-scenarios-again) use the current routes.
- **Stack:** the full Docker stack (PostgreSQL, backend, frontend) on a developer machine, started with `docker-compose.yml`, the production layout. R2 was also run with `docker-compose.dev.yml`, the development server layout.
- **Live stream:** the `demo` service of the stack. It logs in as a demo streamer and sends 2 video and 2 audio tracks over SRT, like FOV Software does.
- **Secrets:** a separate `.env` with test values only.
- **Tools:** `curl` for requests, `docker stop` and `docker start` to cut a service.

How to run them again is described [at the end of this page](#how-to-run-the-scenarios-again).

---

## R1. Malformed input

**Goal.** Check that bad requests are refused without breaking anything, on the website API and on the registration endpoint used by FOV Software.

**Expected.** Each request is refused with a 4xx code and a readable message. The backend keeps running. Logs say what was refused.

**What happened:**

| Request | Expected | Actual |
| :--- | :--- | :--- |
| `POST /api/auth/register` with broken JSON (`{"username": "bob", `) | 400 | ✅ `400 {"error":"Expected double-quoted property name in JSON at position 20 ..."}` |
| `POST /api/auth/register` with wrong types (`username: 42`, `email: ["x"]`, `password: null`) | 400 with a message per field | ✅ 400, with one message each for `username`, `email` and `password` |
| `POST /api/auth/login` with an empty object | 400 | ✅ `400 {"errors":{"login":"Username or email is required","password":"Password is required"}}` |
| `POST /ffmpeg/register` with broken JSON | 400 | ✅ `400 {"error":"Unexpected end of JSON input"}` |
| `POST /ffmpeg/register` with `tracks: -3`, then `tracks: "abc"` | 400 | ✅ `400 {"error":"Invalid 'video tracks' parameter."}` |
| `POST /ffmpeg/register` with an unknown stream key | 401 | ✅ `401 {"error":"Invalid stream key"}` |
| `POST /ffmpeg/register` with 500 video tracks and an unknown key | Refused | ✅ 401: the key is checked before anything is started |
| `POST /api/auth/register` with a 7 MB body (the limit is 6 MB) | 413 | ✅ `413 {"error":"request entity too large"}` |
| `GET /api/categories/1 OR 1=1` | 404 | ✅ `404 {"error":"Categorie not found"}`: the id is checked before it reaches the database |
| `GET /api/hls/../../../etc/passwd` | No file served | ✅ 404 |
| `GET /` after all of the above | 200 | ✅ 200: the backend kept running |

**Unexpected:** the logs. When the JSON is malformed, the backend logs a 17-line stack trace and the raw body of the request. With a login request, the password is written in clear:

```text
backend-1  |   body: '{"login":"FOVDemo","password":"MySecretPassw0rd!",}',
backend-1  | POST /api/auth/login 400 1.203 ms - 90
```

**Verdict.** ✅ The system behaved as expected. ❌ The logs leak passwords from malformed requests, and are noisy for simple client errors (debt item D21).

---

## R2. PostgreSQL stops during a live stream

**Goal.** See what happens to the site and to a live stream when the database disappears, then comes back.

**Expected.** Pages that need the database fail with an error. The live stream keeps playing, because video does not go through the database. Everything works again once the database is back.

### Run 1: production layout

| Time | Event |
| :--- | :--- |
| 15:37:53 | Before the cut: every endpoint answers 200, including the HLS playlist of the live stream |
| 15:37:54 | `docker stop` on the database |
| 15:37:59 (+5 s) | **No endpoint answers, not even the video.** The backend container is restarting (2 restarts). |
| 15:38:24 (+30 s) | Still nothing. 7 restarts. |
| 15:38:25 | `docker start` on the database |
| 15:38:31 | The API answers again: 38 seconds after the cut, 6 seconds after the database |
| 15:38:56 | The stream exists again, but with 0 tracks: the live stream has ended |
| about 15:39:30 | The stream is back with its 4 tracks, because the demo service registered it again by itself |

Backend logs, relevant lines only:

```text
💥 Uncaught exception: error: terminating connection due to administrator command
⏳ uncaughtException received, gracefully shutting down ffmpeg processes...
   Stopping stream u1...
✅ All ffmpeg processes stopped
Unable to start backend: Error: getaddrinfo ENOTFOUND fov-db     (6 times, one per restart)
✅ Connected to BDD
🚀 Server listening on http://localhost:4000
```

**Why.** The database driver keeps idle connections open. When PostgreSQL closes them, the driver reports an error that nothing in our code listens for (`pool.on('error')` is missing in `backend/src/db.js`). Node.js turns it into an uncaught exception, and the backend shuts down. The startup check then fails until the database is back, and Docker keeps restarting the backend.

### Run 2: development server layout

The development server runs `docker-compose.yml` with `docker-compose.dev.yml`, which puts the HLS folder in memory (`tmpfs`).

| Time | Event |
| :--- | :--- |
| 15:34:52 | `docker stop` on the database. The backend crashes the same way as in run 1. |
| 15:34:55 | On restart, the backend fails **before** even trying the database: `Error: EACCES: permission denied, mkdir '/var/media/hls'` |
| 15:36:12 | `docker start` on the database. It is healthy a few seconds later. |
| 15:36:57 | The backend is still failing (10 restarts). The API stays down until someone recreates the container. |

**Why.** We reproduced it alone. When Docker creates the container, the `tmpfs` mount is writable by everyone (`drwxrwxrwt root`). When Docker **restarts** the same container, the mount comes back as `drwxr-xr-x root`. The backend runs as the `node` user, so it can no longer create its folder.

**Verdict.** ❌ The backend falls over instead of degrading, and every live stream ends (debt item D19). ❌ On the development server, it cannot even restart (debt item D20). ✅ With the production layout, it does come back by itself, 6 seconds after the database.

---

## Update — December 12, 2026: R1 and R2 after the D19/D21 fixes

The December 10 results above are kept as the record of those runs. The two faults they found were fixed together in [web-fov PR #258](https://github.com/Flexible-Output-View/web-fov/pull/258) (debt items D19 and D21). What the fix changes, point by point:

| Check | Before the fix | After the fix |
| :--- | :--- | :--- |
| PostgreSQL closes the idle pool connections (`57P01`) | The error has no listener: the process crashes, every FFmpeg stops, Docker restarts the backend in a loop (R2) | `PostgreSQL pool error: ...` is logged on one line and the dead client is dropped; the pool reconnects on the next query |
| `GET /api/categories` while PostgreSQL is down | 500 | `503 {"error":"Database unavailable"}` |
| Stream registration (`/api/ffmpeg/register`) and stop while PostgreSQL is down | 500 | `503 {"error":"Database unavailable"}` (a new registration cannot be checked without the database; a stream that is already running is not affected) |
| HLS playlist of a live stream while PostgreSQL is down | 200 in isolation, but the real backend died before serving anything (R2) | 200: playback never needed the database |
| Malformed login JSON (`{"password":"...",}`) | 400, and the password written in clear in an 11-line stack trace (R1) | 400 unchanged, and one log line: `POST /api/auth/login 400: Malformed JSON in request body` |
| Stop request whose stream key cannot be checked | The stream key written in the log | Only the error message is logged; the key never appears |

**How this replay was run.** No Docker was available on the machine used for the fix, so R1/R2 were replayed in a targeted harness instead of with `docker stop`: the real `pg` pool emitting the `57P01` admin-shutdown error, the real categories and media routes against an unreachable database, and the real JSON parser fed with the malformed login body from R1. The same checks are also covered by automated tests in `web-fov` (`db.test.js`, `errorHandler.test.js`, `mediaServer.test.js`; the full backend suite passes, 344 tests). The full Docker replay of R2 was done the next day (see below). D20 is unchanged by this fix: it was fixed separately on December 13 (see the [D20 check](#d20-check--december-13-2026)).

---

## R2 replay — December 13, 2026

We ran R2 again as on December 10: the full Docker stack with the production layout (`docker-compose.yml`), and the demo stream sending 2 video and 2 audio tracks. The code is commit `98b54be` of `web-fov`, which has the same code as `dev` (`f935d8f`). Times are in UTC.

| Time | Event |
| :--- | :--- |
| 13:12:41 | `docker stop` on the database |
| 13:12:47 (+6 s) | `/api/categories` and `/api/health` answer 503. **The video playlist answers 200, with new segments.** |
| 13:13:27 (+46 s) | Same result at each check since the cut: the stream went from segment 3 to segment 13, and the backend did not restart. `docker start` on the database. |
| 13:13:31 | Every endpoint answers 200, 4 seconds after the database started. The stream is still listed, with its 4 tracks. |
| 13:14:06 | The stream continues, at segment 28. Still no restart. |

Backend logs, relevant lines only:

```text
ERROR [db] PostgreSQL pool error {"code":"57P01","message":"terminating connection due to administrator command"}
ERROR [api] Error processing stream {"streamId":"u1","message":"getaddrinfo ENOTFOUND fov-db"}
```

| | December 10 | December 13 |
| :--- | :--- | :--- |
| Backend restarts | 7 | 0 |
| Live stream | Ended | Never stopped |
| Back to normal after the database | 6 seconds for the API, about 1 minute for the stream | 4 seconds for the API, nothing to recover for the stream |

**What we noticed.** During the outage, `GET /api/streams/available` answers `200 []` instead of an error. Viewers who are already watching see no difference, but the home page says that nobody is live (debt item D23).

**Verdict.** ✅ The backend now degrades as we decided in [When a Dependency Goes Down](./dependency_failures.md).

---

## D20 check — December 13, 2026

The development server can now restart its backend. The fix is one line in `docker-compose.dev.yml` ([web-fov PR #261](https://github.com/Flexible-Output-View/web-fov/pull/261)): `mode: 01777` on the `tmpfs` folder, so that it stays writable when Docker restarts the container.

Losing PostgreSQL no longer stops the backend, so we stopped the backend process ourselves (`kill -TERM 1` inside the container). We did it on the full stack with the development server layout and the demo stream running, once without the new line and once with it.

| | Without the line | With the line |
| :--- | :--- | :--- |
| HLS folder after the restart | `drwxr-xr-x root` | `drwxrwxrwt root` |
| API 5 seconds later | 502 | 200 |
| API 1 minute later | No answer, 10 restarts (`EACCES: permission denied`) | 200, 1 restart |
| Demo stream | Does not come back | Back with its 4 tracks within 15 seconds, because the demo service registers it again |

**Verdict.** ✅ The backend comes back by itself on the development server too. The live streams still end when it restarts ([issue #112](https://github.com/Flexible-Output-View/web-fov/issues/112)).

---

## How to run the scenarios again

From a copy of `web-fov` `dev`, with a `.env` that uses test values only. Since PR #219, everything goes through the `nginx` service on port 4200:

```bash
docker compose -f docker-compose.yml up -d --build           # production layout
# docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d --build   # development server layout
curl -s localhost:4200/api/streams/available                 # wait until the demo stream has 4 tracks
```

| Scenario | Commands |
| :--- | :--- |
| R1 | `curl -X POST localhost:4200/api/auth/register -H 'Content-Type: application/json' --data '{"username": "bob", '` and the other requests of the R1 table, with `/api/ffmpeg/register` instead of `/ffmpeg/register`. Then `docker compose logs backend`. |
| R2 | `docker stop <project>-fov-db-1`, query `localhost:4200/api/categories` for a minute, then `docker start <project>-fov-db-1` |

Stop everything with `docker compose down -v`. The `-v` option also deletes the test database.
