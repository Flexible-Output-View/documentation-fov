# Logs

> **Last Updated:** December 13, 2026

A useful log line answers 4 questions: **what** happened, **when**, in **which part** of the system, and with **enough context** to act on it. This page shows where each part of FOV writes its logs, how well they answer these questions today, how to use them during an incident, and what we are changing.

## Where the logs are

| Part | Where | How to read them |
| :--- | :--- | :--- |
| Backend (API, ingest, chat) | Standard output of the `backend` container | `docker compose logs --since 15m backend`. Every line already starts with its own UTC time. |
| Reverse proxy | Standard output of the `nginx` container | `docker compose logs -t nginx`. A `502` here means that nginx could not reach the backend. |
| Database | Standard output of the `fov-db` container | `docker compose logs -t fov-db` |
| Container restarts | Docker | `docker compose ps`, and `docker inspect -f '{{.RestartCount}}' <container>` |
| FOV Software | OBS log file: `~/.config/obs-studio/logs/` (Linux), `%APPDATA%\obs-studio\logs\` (Windows), `~/Library/Application Support/obs-studio/logs/` (macOS) | In OBS: Help → Log Files → View Current Log. Every FOV line contains `FOV`. |
| Website and player | The browser console of each viewer (F12) | Only on the viewer's machine. Nothing is sent to the server. |
| CI | GitHub Actions | The workflow run page on GitHub |

## How good they are today

| | What | When | Where | Context |
| :--- | :--- | :--- | :--- | :--- |
| **FOV Software** | ✅ A sentence per event, logged at the `info`, `warning` or `error` level | ✅ OBS adds the time to every line | ✅ Every line starts with `FOV Service` or `FOV:` | ✅ Backend address, HTTP code, and the backend's answer |
| **Backend, ingest** | ✅ One line per event (`Stream registered`, `FFmpeg exited`) | ✅ ISO 8601 time at the start of every line | ✅ `[ingest]` on every line | ✅ Track counts, port, FFmpeg exit code |
| **Backend, API** | ✅ One line per request (`GET /api/health 200`), except HLS video segments, with the error detail for a 5xx | ✅ ISO 8601 time at the start of every line | ✅ `[api]`, `[db]`, `[chat]` or `[server]` | ✅ Request id (also returned in `X-Request-Id`), method, path, status, duration; 503 refusals name the stream and the number of ports in use. |
| **Player** | ✅ One line per event | ⚠️ Browser time, on the viewer's machine only | ✅ `[FOV]` and the track name, for example `[FOV] [BigBuckBunny]` | ✅ Buffer, drift and hls.js error details |

Examples, copied from our tests:

```text
# Backend: a stream ends. Clear, and names the stream.
2026-12-13T10:12:44.301Z INFO  [ingest] FFmpeg exited {"streamId":"u1","code":255,"signal":null,"activeStreams":0}

# Backend: the database is unreachable at startup. Clear cause.
2026-12-13T10:12:40.010Z ERROR [server] Unable to start backend {"code":"ENOTFOUND","message":"getaddrinfo ENOTFOUND fov-db","stack":"Error: getaddrinfo ENOTFOUND fov-db\n    at ..."}

# Backend: a request refused because every SRT port is taken. Names the stream.
2026-12-13T10:15:02.481Z ERROR [api] POST /api/ffmpeg/register 503 {"requestId":"b7f3c2","method":"POST","path":"/api/ffmpeg/register","status":503,"durationMs":96,"error":{"message":"No SRT ports available","streamId":"u14","portsInUse":12}}

# Player: a track cannot load. Names the track and the hls.js error.
[FOV] [BigBuckBunny] FATAL networkError: levelLoadError
```

## Problems found during our tests

| Problem | Effect | Status |
| :--- | :--- | :--- |
| **Passwords and stream keys in the logs.** On malformed JSON the raw request body was logged, passwords included, and a failed stop request logged the stream key itself. | Anyone who can read the logs could read passwords, or stream with someone else's key | Fixed on December 12, 2026: the error handler records only a log-safe message and the stop endpoint never logs the key (D21). |
| **No time in the line itself.** Times only came from Docker. | Logs copied out of Docker lost their time | Fixed on December 13, 2026: every line starts with an ISO 8601 UTC timestamp (D15). |
| **FFmpeg progress flooded the backend log.** FFmpeg writes a line per segment and a progress line every second, for each stream. | Real events were lost among the FFmpeg lines | Fixed on December 13, 2026: FFmpeg stderr is read line by line, progress goes to `DEBUG` and errors stay at `ERROR` (D15). Set `LOG_LEVEL=debug` to see it. |
| **Stack traces for client errors.** A malformed request (400) produced 17 lines. | Client mistakes looked like server failures | Fixed: one line at `INFO`, without a stack trace (D15). |
| **The same failure logged several times.** A Twitch failure was logged 3 times. | One incident looked like three | Fixed on December 13, 2026: the token helper and the route no longer log, and the request logger writes the single 500 line (D15). |
| **Refusals without context.** A 503 did not say which stream, nor that all ports were taken. | The team could not tell who was refused, or why | Fixed on December 13, 2026: the 503 line carries `streamId` and `portsInUse` (D15). |
| **Viewer-side errors stay in the browser.** | The team does not know when viewers see frozen streams | Tracked as debt item [D23](../code_quality.md#3-technical-debt-log). |

The log format problems were tracked as D15 and D21 in [Code Quality Measurements](../code_quality.md#3-technical-debt-log); D21 was fixed on December 12, 2026 and D15 on December 13, 2026.

## Using the logs during an incident

FFmpeg progress is hidden by default (`LOG_LEVEL=info`), so no `grep` filter is needed. The request line includes its `requestId`, which is also the `X-Request-Id` response header, so a user report can be traced to one line.

| Symptom | Where to look | What to search for |
| :--- | :--- | :--- |
| A streamer says that OBS refuses to start streaming | The streamer's OBS log | `FOV`. The line gives the HTTP code and the backend's answer, for example `FOV: Backend returned error [HTTP 503]: {"error":"No SRT ports available"}`. |
| Same, on the backend side | `docker compose logs --since 15m backend` | `POST /api/ffmpeg/register` and its status code; a 503 carries `streamId` and `portsInUse` |
| Viewers say that a stream is frozen | `docker compose logs --since 15m backend` | `[ingest] FFmpeg exited` with `streamId` and `code` |
| The site does not answer | `docker compose ps`, then `docker compose logs --since 15m backend` | A growing restart count, then `[ingest] Uncaught exception` (cause of the crash) or `[server] Unable to start backend` (cause of the failed restart) |
| The database is suspected | `docker compose logs fov-db`, and the backend logs | `terminating connection`, `ENOTFOUND fov-db`, `ECONNREFUSED` |
| "Catégories populaires" is empty | Backend logs | `[api] GET /api/twitch/top-categories 500`. The `error` part of the line gives the reason. |

## The format

Every backend line follows the same pattern (`backend/src/logger.js`):

```text
2026-12-13T10:37:54.123Z ERROR [db] Connection to PostgreSQL lost {"code":"57P01","host":"fov-db"}
2026-12-13T10:41:02.481Z ERROR [api] POST /api/ffmpeg/register 503 {"requestId":"b7f3c2","method":"POST","path":"/api/ffmpeg/register","status":503,"durationMs":96,"error":{"message":"No SRT ports available","streamId":"u14","portsInUse":12}}
2026-12-13T10:41:05.010Z INFO  [api] POST /api/auth/login 400 {"requestId":"a41d99","method":"POST","path":"/api/auth/login","status":400,"durationMs":1.2,"error":{"message":"Malformed JSON in request body"}}
```

- **When:** an ISO 8601 time in UTC, at the start of the line.
- **What:** a level (`ERROR`, `WARN`, `INFO`, `DEBUG`) and one sentence.
- **Where:** the component in brackets: `api` (Twitch requests included), `ingest`, `db`, `chat`, `server`.
- **Context:** the identifiers needed to act, such as stream, route, request identifier, HTTP code and duration.

Rules:

1. Never log request bodies, passwords, tokens or stream keys. Streams are identified by their user id (`u1`).
2. Log a failure once, where it is handled. The request logger writes the single line for an HTTP failure; the error handler only records a log-safe description.
3. Client errors (4xx) take one line at `INFO`, without a stack trace. Stack traces are for server errors (5xx), at `ERROR`.
4. FFmpeg progress goes to the `DEBUG` level, which is off by default. FFmpeg errors stay at `ERROR`. Set `LOG_LEVEL=debug` to inspect the FFmpeg output.
