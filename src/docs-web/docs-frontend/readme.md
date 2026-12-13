# FOV Frontend Documentation

The frontend is the website of [fovapp.live](https://fovapp.live), built with Angular 20. It lists the live streams, and plays each video and audio track of a stream with a layout chosen by the viewer.

## Run It on Your Machine

You need Node.js 22, and a running backend: see [Run the Website Without Docker](../docs-backend/DEVELOPMENT.md#run-the-website-without-docker).

```bash
cd fov-angular
npm ci
sed 's|API_URL_HERE|http://localhost:4000/api|' src/environments/environment.example.ts > src/environments/environment.ts
npm start     # http://localhost:4200
```

`environment.ts` holds the address of the API. Git ignores it. Without this file, the build stops with `Could not resolve ".../environments/environment"`.

## Pages

| Address | Page |
| :--- | :--- |
| `/` | Home: live streams and categories |
| `/discover`, `/discover/<category>` | Categories and live streams |
| `/followed` | Channels and categories you follow |
| `/stream/<username>` | Player and chat |
| `/<username>` | Public profile |
| `/how-does-it-work` | Presentation of FOV |
| `/login`, `/register` | Account |
| `/profile`, `/profile/personal_settings` | Your profile and settings |
| `/dashboard/stream` | Stream settings and stream key |

The routes are in `src/app/app.routes.ts`. Each page is loaded only when the visitor opens it.

## Code

| Folder | Content |
| :--- | :--- |
| `src/app/pages/` | One folder per page |
| `src/app/components/` | Shared parts. `fov-player/` is the multi-track player |
| `src/app/services/` | Calls to the API, login, chat, viewer count |
| `src/app/guards/`, `src/app/interceptors/` | Pages that need a login, login token added to the requests |
| `src/app/utils/` | Check and resize of the images before sending them |
| `src/app/accessibility/`, `a11y/` | Accessibility tests |

### The Player

`fov-player.component.ts` does four things:

1. asks the API for the tracks of the stream;
2. plays each track with its own [hls.js](https://github.com/video-dev/hls.js) instance, and keeps them in sync;
3. recovers from network and decoding errors;
4. lets the viewer move, resize, hide and mix the tracks, and saves the layout in the browser.

How we got there: [Multi-track Video Player Researches](../../r&d-benchmarks/multi-track%20video%20player/researches.md) and [Performances](../../r&d-benchmarks/multi-track%20video%20player/performances.md).

## Commands

| Command | Purpose |
| :--- | :--- |
| `npm start` | Start, and reload when a file changes |
| `npm run build` | Build for production |
| `npm test` | Tests, in headless Chrome |
| `npm run test:a11y` | Accessibility check of every page |
| `npm run format` | Format the code with Prettier. CI checks it |

Details: [Running the Tests](../running_tests.md#frontend-tests).

## Read More

- [Deployment](./DEPLOYMENT.md)
- [Testing Policy](../../testing_policy.md)
- [Code Quality Measurements](../../code_quality.md#frontend-typescript-and-angular)
