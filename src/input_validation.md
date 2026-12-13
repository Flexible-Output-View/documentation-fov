# Input Validation and Error Handling

> **Last Updated:** December 13, 2026

This page lists the data FOV receives from outside, how each piece is checked, and what happens when it is invalid. It describes the current `web-fov` backend and `obs-studio-fov` `master` (`baf048dd1`).

For failures that are not about bad data, such as a service that stops or a streamer who disconnects, see [Resilience](./resilience.md).

## Our rules

1. **The server checks everything.** The website checks forms too, but only to help the user: anyone can call the API without it.
2. **Invalid data is refused, not guessed.** The request stops there and nothing is saved. There are two exceptions: invisible characters are removed from texts, and a track name that is too long is cut, because a bad name should not stop a stream.
3. **Checks come first**, before the database, the disk or FFmpeg are used.
4. **The error says what to fix, and never how FOV works inside.** Unexpected errors only answer `Internal Server Error`.

## Where data comes from

| Source | Data | Checked in |
| :--- | :--- | :--- |
| A user of the website | Account, profile, images, stream settings, chat messages, search | Backend: `utils/auth.js`, `utils/validation.js`, `routes/` |
| Any HTTP client | Request size, number of requests, page and stream names in the address | Backend: `middleware/security.js`, `routes/` |
| FOV Software | Stream key, number of tracks, track names | Backend: `mediaServer.mjs`, `streamKey.js`, `streamTrackUtils.js` |
| The backend, seen from FOV Software | Address where the video must be sent | `obs-studio-fov`: `fov_service.cpp` |
| Twitch | Popular categories | Backend: `routes/twitch.js` |
| Files | Image chosen by the user, layout saved in the browser, track list on disk | Frontend: `image-upload.ts`, `fov-player.component.ts`, `auth.service.ts` · Backend: `streamTrackUtils.js`, `schema.js` |

## What we check

The "Tests" column names the files that prove each rule. Backend tests are in `backend/src/__tests__/`, frontend tests are next to the code they test.

### Accounts, profiles and stream settings

| Data | Accepted | If invalid | Tests |
| :--- | :--- | :--- | :--- |
| Username | 3 to 30 letters, digits or `_`, and not a name used by the site (`admin`, `login`, `api`...) | 400, with a message for this field | `auth-utils.test.js`, `auth.test.js` |
| Email | An email format, 254 characters at most, without null characters | 400, with a message for this field | `auth-utils.test.js` |
| Password | 8 to 72 characters | 400, with a message for this field | `auth-utils.test.js`, `users.test.js` |
| Username and email at registration | Not used by another account | 409 | `auth.test.js` |
| Username and password at login | They match an account. The login field cannot contain a null character. | 400 for a null character, otherwise 401 `Invalid credentials`, without saying which one is wrong | `auth.test.js`, `auth-utils.test.js` |
| Login token | Signed by us and not expired | 401 | `auth-middleware.test.js` |
| Bio | Text, 300 characters at most | 400 | `users.test.js` |
| Stream title and description | Text, 1 to 255 characters for the title, 2,000 at most for the description | 400 | `streamSettings.test.js` |
| Visibility | `public`, `unlisted` or `private`, also enforced by the database | 400 | `streamSettings.test.js` |
| Category | The number of a category that exists | 400 | `streamSettings.test.js` |
| Avatar, banner and thumbnail | PNG, JPEG, GIF or WebP, 3 MB at most. The first bytes must match the announced type, so a renamed file is refused. Links to other sites and SVG files are refused. | 400 | `validation.test.js`, `users.test.js` |

Two more rules apply to all texts (bio, title, description, chat, track names):

- **Invisible characters are removed**: control characters, and those that reverse the reading direction, which can be used to disguise a text.
- **Text that looks like HTML or SQL is kept as it is.** It stays plain text: Angular escapes it on screen, and SQL queries receive values separately from the query.

### Chat, viewer count, search and addresses

| Data | Accepted | If invalid | Tests |
| :--- | :--- | :--- | :--- |
| Chat message | Text, 1 to 500 characters, from a logged-in user | 400 or 401. On the live connection, the sender gets a `chat-error` with the same message. | `chat.test.js`, `chatSocket.test.js` |
| Stream and visitor identifiers | 1 to 120 letters, digits, `_` or `-` | 400, or 404 when opening a page | `viewerPresence.test.js`, `streams.test.js` |
| Search | 50 characters at most, without null characters. `%` and `_` are searched as normal characters. | Empty list | `users.test.js` |
| Category or stream number in the address | Digits only, and no larger than 2147483647 (the PostgreSQL `integer` limit) | 404 | `categories.test.js`, `streams.test.js` |
| `Host` header | A valid host name, port and protocol | 400 `Invalid Host header` | `streams.test.js` |

### Stream registration (FOV Software to backend)

| Data | Accepted | If invalid | Tests |
| :--- | :--- | :--- | :--- |
| Stream key | `fov_` followed by 43 characters, and known in the database. The format is checked before any database query. | 401 `Invalid stream key`. FFmpeg is not started. | `mediaServer.test.js`, `streamKey.test.js` |
| Number of video and audio tracks | 1 to 16 of each (`MAX_TRACKS` setting) | 400 | `mediaServer.test.js` |
| Track names | A list with no more names than the track limit. Each name is cleaned and cut at 100 characters. | 400 if it is not a list, or if the list is too long | `streamTrackUtils.test.js` |

The folder where the video is written comes from the account linked to the key, never from text sent by the client. So a key such as `../../etc` cannot reach another folder.

### Backend answer (backend to FOV Software)

FOV Software also checks what it receives. It waits 3 seconds at most, and streaming does not start if:

- the server address typed by the streamer is not a valid `http` or `https` URL;
- the answer is an error (except in case S5 below), is not valid JSON, or has no `srtUrl`;
- `srtUrl` is not a valid `srt` address. In this case, and when the answer cannot be read, FOV Software also asks the backend to free the registration.

The messages are listed in [Anticipated Failure Cases](./resilience/failure_cases.md#1-streamer-side-fov-software) (S1 to S6). These checks come from reading the code: the fork has no unit tests.

### Twitch

| Data | Accepted | If invalid | Tests |
| :--- | :--- | :--- | :--- |
| Number of categories asked by the client | A whole number from 1 to 100 | 400 | `twitch.test.js` |
| Twitch answer | A success status | 500 `Internal Server Error`. The section stays empty and the rest of the site works. | `twitch.test.js` |

### Files

| Data | If invalid | Tests |
| :--- | :--- | :--- |
| Image chosen by the user | The website refuses any type other than PNG, JPEG, WebP and GIF, files that are too big (2 MB for an avatar, 4 MB for a banner, 5 MB for a thumbnail), and files the browser cannot open. The image is then resized and saved again, so only the picture is sent. | `image-upload.spec.ts`, `stream-config.component.spec.ts` |
| Layout saved in the browser | If it cannot be read, it is deleted and the default layout is used | `fov-player.component.spec.ts` |
| User saved in the browser | If it cannot be read, it is ignored | `auth.service.spec.ts` |
| Track list on disk (`meta.json`) | If it cannot be read, the backend uses the running stream, or looks at the video files | `streamTrackUtils.test.js` |
| Images saved before these rules existed | Removed from the database when the backend starts | `schema.test.js`, `postgres.integration.test.js` |

## Limits on size and number of requests

Valid data can still be a problem when there is too much of it.

| Limit | Value | Beyond it |
| :--- | :--- | :--- |
| Size of a request | 100 KB, and 9 MB for the two routes that receive images | 413 |
| All API requests, except video | 1,500 per minute and per IP address | 429 |
| Failed logins, registrations, password changes and account deletions | 20 per 15 minutes and per IP address, all together. Successful ones are not counted. | 429 |
| Profile and stream settings updates | 60 per 15 minutes and per account | 429 |
| Chat messages | 10 every 10 seconds and per account | 429, or `chat-error` |
| Stream registration and stop | 30 per minute and per IP address | 429 |
| Chats joined by one connection | 10 | `chat-error` |
| Viewers counted per stream | 5,000 | New viewers can watch but are not counted |

These limits are tested in `security.test.js`, `chatSocket.test.js` and `viewerPresence.test.js`.

## What the server answers

The API answers errors in JSON: `{"error": "..."}`, or `{"errors": {"field": "..."}}` when a form has several fields.

| Code | Meaning |
| :--- | :--- |
| 400 | The data is missing or invalid |
| 401 | Not logged in, wrong password or wrong stream key |
| 404 | Nothing exists at this address, or it is private |
| 409 | Already used, or already streaming |
| 413 | The request is too big |
| 429 | Too many requests |
| 500 | Unexpected error. The details are in the server logs, not in the answer. |
| 503 | The server cannot start this stream for now |

On the website, the message is shown next to the form or the field.

## Check on the real backend

The tests replace the database with a fake one, so on December 12, 2026 we also sent invalid data to the real backend (`776aad7`) with a real PostgreSQL database, without `nginx` in front:

| What we sent | Answer |
| :--- | :--- |
| A login request cut in the middle (invalid JSON) | ✅ 400 |
| A list, an object and a number instead of the username, email and password | ✅ 400, one message per field |
| `' OR 1=1 --` as a login | ✅ 401 |
| A 200 KB login request | ✅ 413 |
| An SVG avatar, an avatar hosted on another site, and a PNG announced as a JPEG | ✅ 400 |
| A bio with invisible characters and a `<script>` tag | ✅ 200. The invisible characters are gone, and the tag is saved as plain text. |
| `/api/categories/1 OR 1=1` | ✅ 404 |
| 17 video tracks | ✅ 400 |
| `../../etc` as a stream key | ✅ 401 |
| 25 wrong passwords in a row | ✅ 401, then 429 once 20 attempts had failed |
| A category number too big for the database | ✅ 404 |
| An email containing a null character | ✅ 400 |
| An invalid `Host` header when listing the streams | ✅ 400 |

The backend kept running during the whole check, and no answer exposed internal details. The three failures found that day were fixed on December 13, 2026, and are now covered by `categories.test.js`, `auth-utils.test.js`, `users.test.js` and `streams.test.js`.

On December 12, all 333 backend unit tests passed, along with the 7 integration tests that use a real PostgreSQL database. The backend suite now has 347 unit tests (7 integration tests are still skipped unless PostgreSQL is available).

## Known gaps

One gap found during this check is now closed: an invalid JSON request was written to the logs in full, passwords included. Since [web-fov PR #258](https://github.com/Flexible-Output-View/web-fov/pull/258), merged into `dev` on December 12, 2026, the log keeps one line without the content of the request (debt item [D21](./code_quality.md#3-technical-debt-log)).

| Gap | Effect | Tracked in |
| :--- | :--- | :--- |
| The three ❌ cases above: numbers too big, null characters (login, email, search) and invalid `Host` headers | The client gets a 500 instead of a clear message. Nothing is saved and the backend keeps running. | [D24](./code_quality.md#3-technical-debt-log) |
| A registered stream that never sends video keeps its port | 12 of them block new streams | [D22](./code_quality.md#3-technical-debt-log) |
| The content of the Twitch answer is not checked, and the request has no time limit of our own | An unexpected answer gives a 500, and a slow one makes the section wait | [A10](./resilience/failure_cases.md#3-api-and-data) |
| The stream key is checked when the stream is registered, not on the video connection itself | FFmpeg accepts the first sender that connects to the port | This page |
