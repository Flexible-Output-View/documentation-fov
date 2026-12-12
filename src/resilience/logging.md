# Logs

> **Last Updated:** December 10, 2026

A useful log line answers 4 questions: **what** happened, **when**, in **which part** of the system, and with **enough context** to act on it. This page shows where each part of FOV writes its logs, how well they answer these questions today, how to use them during an incident, and what we are changing.

## Where the logs are

| Part | Where | How to read them |
| :--- | :--- | :--- |
| Backend (API, ingest, chat) | Standard output of the `backend` container | `docker compose logs -t --since 15m backend`. The `-t` option adds the time of each line. |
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
| **Backend, ingest** | ✅ One line per event (`Stream registered`, `FFmpeg ... exited`) | ⚠️ Only with `docker compose logs -t` | ✅ The message names the stream (`u1`) and the port | ✅ Track counts, port, FFmpeg exit code |
| **Backend, API** | ⚠️ One line per request (`POST /api/auth/login 400 1.203 ms`), plus the raw error for failures | ⚠️ Only with `docker compose logs -t` | ⚠️ Only some messages have a prefix (`[chatSocket]`, `[/available]`). The generic error handler does not say which route failed. | ❌ No user or request identifier. Refusals such as `503 No SRT ports available` do not say which stream was refused. |
| **Player** | ✅ One line per event | ⚠️ Browser time, on the viewer's machine only | ✅ `[FOV]` and the track name, for example `[FOV] [BigBuckBunny]` | ✅ Buffer, drift and hls.js error details |

Examples, copied from our tests:

```text
# Backend: a stream ends. Clear, and names the stream.
ℹ️ FFmpeg for stream u1 exited (code=255 signal=null)

# Backend: the database is unreachable at startup. Clear cause.
Unable to start backend: Error: getaddrinfo ENOTFOUND fov-db

# Backend: a request refused because the server is full. No context.
# (Copied from a test before PR #219. The route is now /api/ffmpeg/register.)
POST /ffmpeg/register 503 96.017 ms - 34

# Player: a track cannot load. Names the track and the hls.js error.
[FOV] [BigBuckBunny] FATAL networkError: levelLoadError
```

## Problems found during our tests

| Problem | Effect | Seen when |
| :--- | :--- | :--- |
| **Passwords and stream keys in the logs (fixed on December 12, 2026).** Before the fix, on malformed JSON the raw request body was logged, passwords included, and when a stop request could not check its stream key (for example while the database is down), the key itself was logged (`mediaServer.mjs`, `Failed to resolve stream key for stop <key>`). | Before the fix, anyone who can read the logs could read passwords, or stream with someone else's key | Passwords: [R1](./scenarios.md#r1-malformed-input), malformed input. Stream key: from the code. |
| **No time in the line itself.** Times only come from Docker. | Logs copied out of Docker lose their time | All |
| **FFmpeg progress floods the backend log.** FFmpeg writes a line per segment and a progress line every second, for each stream. | Real events are lost among the FFmpeg lines | All |
| **Stack traces for client errors (fixed for API errors on December 12, 2026).** Before the fix, a malformed request (400) produced 17 lines; the central error handler now logs one line. | Client mistakes looked like server failures | [R1](./scenarios.md#r1-malformed-input), malformed input |
| **The same failure logged several times.** A Twitch failure is logged 3 times. | One incident looks like three | Twitch refuses our credentials ([A10](./failure_cases.md#3-api-and-data)) |
| **Refusals without context.** A 503 does not say which stream, nor that all ports are taken. | The team cannot tell who was refused, or why | All ingest ports are taken ([I4](./failure_cases.md#2-ingest-backend-media-server)) |
| **Viewer-side errors stay in the browser.** | The team does not know when viewers see frozen streams | A stream ends or the server is lost during playback ([V5](./failure_cases.md#4-viewer-side-website-and-player)) |

These problems are tracked in [Code Quality Measurements](../code_quality.md#3-technical-debt-log): D15 for the remaining log format problems, and D21 for the passwords and the stream key (fixed on December 12, 2026, in [web-fov PR #258](https://github.com/Flexible-Output-View/web-fov/pull/258)).

## Using the logs during an incident

Remove the FFmpeg progress lines first: add `| grep -v -E '\[hls @|frame='` after any backend command below.

| Symptom | Where to look | What to search for |
| :--- | :--- | :--- |
| A streamer says that OBS refuses to start streaming | The streamer's OBS log | `FOV`. The line gives the HTTP code and the backend's answer, for example `FOV: Backend returned error [HTTP 503]: {"error":"No SRT ports available"}`. |
| Same, on the backend side | `docker compose logs -t --since 15m backend` | `POST /api/ffmpeg/register` and its status code |
| Viewers say that a stream is frozen | `docker compose logs -t --since 15m backend` | `FFmpeg for stream u<id> exited`: the stream ended on the ingest side |
| The site does not answer | `docker compose ps`, then `docker compose logs -t --since 15m backend` | A growing restart count, then `Uncaught exception` (cause of the crash) or `Unable to start backend` (cause of the failed restart) |
| The database is suspected | `docker compose logs -t fov-db`, and the backend logs | `terminating connection`, `ENOTFOUND fov-db`, `ECONNREFUSED` |
| "Catégories populaires" is empty | Backend logs | `Error getting Twitch token` |

## The format we are moving to

Every backend line will follow the same pattern:

```text
2026-12-10T15:37:54.123Z ERROR [db] Connection to PostgreSQL lost {"code":"57P01","host":"fov-db"}
2026-12-10T15:41:02.481Z WARN  [ingest] Stream refused: no SRT port available {"streamId":"u14","portsInUse":12}
2026-12-10T15:41:05.010Z INFO  [api] POST /api/auth/login 400 {"durationMs":1.2,"requestId":"b7f3c2"}
```

- **When:** an ISO 8601 time in UTC, at the start of the line.
- **What:** a level (`ERROR`, `WARN`, `INFO`, `DEBUG`) and one sentence.
- **Where:** the component in brackets: `api`, `ingest`, `db`, `chat`, `twitch`.
- **Context:** the identifiers needed to act, such as stream, user, route, request identifier, HTTP code and duration.

Rules:

1. Never log request bodies, passwords, tokens or stream keys. Streams are identified by their user id (`u1`), as almost every message already does.
2. Log a failure once, where it is handled.
3. Client errors (4xx) take one line, without a stack trace. Stack traces are for server errors (5xx).
4. FFmpeg progress goes to the `DEBUG` level, which is off by default. FFmpeg errors stay at `ERROR`.
