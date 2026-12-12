# Regressions Caught by Tests

> **Last Updated:** December 12, 2026

This page documents regressions in the FOV web platform (`web-fov`) and in FOV Software (`obs-studio-fov`), and the automated tests that catch them. For each one it gives what broke, which test catches it, when, and the fix. It has two parts:

- **[Part 1](#part-1-regressions-caught-by-the-pipeline):** 3 regressions that the pipeline caught by itself, with tests that already existed.
- **[Part 2](#part-2-bugs-found-by-hand-now-covered-by-tests):** 3 bugs in the web player that were found by hand or through an issue, and that tests now cover.

## Part 1: Regressions caught by the pipeline

In these 3 cases, the pipeline was green, a change broke something that worked, and an existing test turned red. Times are in Paris time (CEST in October, CET in November and December), and give the start of each run.

GitHub deletes the logs of a run after 90 days by default, so each case includes a screenshot of the log, taken on December 12, 2026.

| # | Repository | What broke | Test that caught it | When | Fix |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `web-fov` | Streams with no tracks were listed again | 2 unit tests of `live-streams.service.spec.ts` (Angular Tests) | October 1, 2026, 14:39 | `6fa2303`, PR [#108](https://github.com/Flexible-Output-View/web-fov/pull/108) |
| 2 | `obs-studio-fov` | FOV streams could no longer start | End-to-end test (FOV Integration Test) | October 23, 2026, 10:18 | `9fa1a5fbc`, PR [#60](https://github.com/Flexible-Output-View/obs-studio-fov/pull/60) |
| 3 | `obs-studio-fov` | FOV Software no longer compiled on Linux | Compilation test (FOV Linux CI & Analysis) | November 26, 2026, 16:10 | `916940d46`, PR [#72](https://github.com/Flexible-Output-View/obs-studio-fov/pull/72) |

---

### Regression 1: streams with no tracks listed again

#### What broke

`getAvailableStreams()`, in `fov-angular/src/app/services/live-streams.service.ts`, only keeps the streams whose `trackCount` is above 0. On October 1, 2026, commit `3ff01bf` merged `main` into `dev` and removed this filter: it had been reverted on `main` on September 10 (`796ce36`), and the merge brought the revert into `dev`. Streams with a `trackCount` of 0 appeared in the list of live streams again.

#### Test that caught it

The [Angular Tests](./continuous_integration.md#angular-tests) workflow, with 2 tests of `live-streams.service.spec.ts` that had been in the suite since September 17:

| Test | Failure |
| :--- | :--- |
| `should filter out streams with trackCount 0` | `Expected 2 to be 1.` |
| `should handle object response with streams key` | `Expected 2 to be 1.` |

![Log of the Angular Tests run: the two tests fail with "Expected 2 to be 1."](./images/ci-regression-1-angular-tests.png)
*The failed run of October 1: both tests fail in the pipeline.*

We ran the full frontend test suite again on a local machine in December 2026, on the 3 commits. The failures in the table above are copied from that run, and match the pipeline log.

| Code under test | Result |
| :--- | :--- |
| Before the merge (`20331f1`) | 19 of 19 tests pass |
| Merge of `main` into `dev` (`3ff01bf`) | 2 failed, 17 passed |
| Fix (`6fa2303`) | 19 of 19 tests pass |

#### Timeline

| Time | Commit on `dev` | Result |
| :--- | :--- | :--- |
| October 1, 14:36 | `20331f1` | ✅ [Angular Tests](https://github.com/Flexible-Output-View/web-fov/actions/runs/36862877485) |
| October 1, 14:39 | `3ff01bf` Merge branch 'main' into dev | ❌ [Angular Tests](https://github.com/Flexible-Output-View/web-fov/actions/runs/36863281037): the 2 tests above fail |
| October 1, 17:01 | `c77b2a2` merge of PR #108, with the fix | ⚠️ [Angular Tests](https://github.com/Flexible-Output-View/web-fov/actions/runs/36880990194): the tests pass, but the run stays red because the coverage upload to Codecov fails |
| October 2, 11:38 | `a9d132a`, next push to `dev` | ✅ [Angular Tests](https://github.com/Flexible-Output-View/web-fov/actions/runs/36990946893) |

The red run did not block the merge of `dev` into `main` at 14:42, so v1.2 was released with the bug; v1.3 contains the fix.

#### Fix

Commit `6fa2303` ("fix(frontend): FIX stream availability filtering"), October 1, 2026, by Hugo Payet, an [external contributor](../external_contribution.md). It puts the filter back. It was merged into `dev` at 17:01 with Pull Request [#108](https://github.com/Flexible-Output-View/web-fov/pull/108).

---

### Regression 2: FOV streams could no longer start

#### What broke

When a stream starts, FOV Software registers it with the backend, which answers with the SRT address to send the video to. Commit `842ac9328` ("FIX: missing response check in fov service"), October 23, 2026, added a check on this answer in `getURL()` (`plugins/flexible-output-view/service/fov_service.cpp`). The check looked for the key `srtURL`, but the API returns `srtUrl`. Every valid answer was refused as incomplete, so no FOV stream could start.

#### Test that caught it

The [FOV Integration Test](../docs-obs/continuous_integration.md#end-to-end-integration-test), at its **Verify Stream via API** step. This end-to-end test streams from FOV Software to a real web stack, then waits up to 180 seconds for the API to list a stream with 2 video tracks and 2 audio tracks.

On the same commit, the Linux, Windows and macOS builds and the static analysis were all green. Only this test saw the bug, because the code was valid C++ and the mistake only showed against the real API.

![Log of the FOV Integration Test: the backend answers 200 with an srtUrl, then FOV Software refuses the answer as incomplete](./images/ci-regression-2-integration-test.png)
*The failed run of October 23: the backend accepts the stream and returns `srtUrl` (line 2418), but FOV Software refuses the answer as incomplete (line 2420), so the stream does not start.*

#### Timeline

| Time | Commit | Result |
| :--- | :--- | :--- |
| October 22, 18:12 | `809cf6cd2` ADD: server and ingest URL checks in fov service | ✅ [FOV Integration Test](https://github.com/Flexible-Output-View/obs-studio-fov/actions/runs/39812051007) |
| October 23, 10:18 | `842ac9328` FIX: missing response check in fov service | ❌ [FOV Integration Test](https://github.com/Flexible-Output-View/obs-studio-fov/actions/runs/39923726291): **Verify Stream via API** fails |
| October 23, 11:09 | `9fa1a5fbc` FIX: typo | ✅ [FOV Integration Test](https://github.com/Flexible-Output-View/obs-studio-fov/actions/runs/39929855379) |

#### Fix

Commit `9fa1a5fbc` ("FIX: typo"), October 23, 2026, replaces `srtURL` with `srtUrl` in the check. Pull Request [#60](https://github.com/Flexible-Output-View/obs-studio-fov/pull/60) was merged into `dev` at 11:43, after the test was green again, so the bug never reached `dev`.

---

### Regression 3: FOV Software no longer compiled on Linux

#### What broke

Commit `dc77d5807` ("UPDATE: fov per-track video settings configuration with better UI"), November 26, 2026, connected the signal `QCheckBox::checkStateChanged` in `frontend/settings/OBSBasicSettings.cpp`. This signal is newer than the Qt version that the build targets, so the Linux build failed.

#### Test that caught it

A compilation test (CI build), not a unit test: the [FOV Linux CI & Analysis](../docs-obs/continuous_integration.md#cross-platform-builds-windows-macos-linux) workflow, job **FOV - Build on Linux**, step **Build (Debug)**. It compiles FOV Software on every push.

![Log of the Linux build: checkStateChanged is not a member of QCheckBox](./images/ci-regression-3-linux-build.png)
*The failed run of November 26: the compiler does not know `checkStateChanged` (line 813), and the build stops.*

#### Timeline

| Time | Commit | Result |
| :--- | :--- | :--- |
| November 26, 13:53 | `6c4406180`, starting point of the branch | ✅ [FOV Linux CI & Analysis](https://github.com/Flexible-Output-View/obs-studio-fov/actions/runs/45823925627) |
| November 26, 16:10 | `dc77d5807` UPDATE: fov per-track video settings configuration with better UI | ❌ [FOV Linux CI & Analysis](https://github.com/Flexible-Output-View/obs-studio-fov/actions/runs/45846419071): **Build (Debug)** fails |
| November 26, 17:06 | `916940d46` FIX: using newer signal than build QT target | ✅ [FOV Linux CI & Analysis](https://github.com/Flexible-Output-View/obs-studio-fov/actions/runs/45855582123) |

#### Fix

Commit `916940d46` ("FIX: using newer signal than build QT target"), November 26, 2026, uses the signal `QCheckBox::toggled` instead. Pull Request [#72](https://github.com/Flexible-Output-View/obs-studio-fov/pull/72) was merged into `dev` on December 10, 2026, so the broken build never reached `dev`.

---

## Part 2: Bugs found by hand, now covered by tests

These 3 bugs in the FOV web player (`web-fov/fov-angular`) were found by hand or through an issue, and their tests were written with the fix. The tests now fail if one of these bugs comes back.

All tests listed in this part are in `fov-angular/src/app/components/fov-player/fov-player.component.spec.ts`. The three fixes and their tests were merged into `dev` with Pull Request [#234](https://github.com/Flexible-Output-View/web-fov/pull/234). The [Angular Tests](./continuous_integration.md#angular-tests) workflow runs them on every push that touches `fov-angular/**` and on every Pull Request to `main` or `dev`.

### Summary

| # | What broke | Found | Fix commit | Tests that catch it |
| :--- | :--- | :--- | :--- | :--- |
| 4 | A fatal media error stopped a track from loading. The player stayed on "Loading the live…" for 20 to 90+ s. | Internal issue #227, fixed December 9, 2026 | `aab0197` | 4 tests in `handleFatalHlsError` |
| 5 | After a MediaSource reset, a paused track sat in a gap before its buffer and stayed stuck for about 20 s. | Internal issue #227, fixed December 9, 2026 | `aab0197` | 4 tests in `skipLeadingBufferGaps` |
| 6 | "Reset layout" ignored the saved layout, put the tracks in the wrong order and could overlap small tracks. | Manual test, fixed December 9, 2026 | `effe25b` | 2 tests in `resetLayout` |

### How each test was checked

Each test was written alongside its fix. To prove that a test really catches its regression, we put the old, buggy code back into the fixed version of the component and ran the player test suite again with `ng test --include=src/app/components/fov-player/fov-player.component.spec.ts`. These runs were done on December 9, 2026.

| Code under test | Result |
| :--- | :--- |
| Fixed code (`effe25b`) | 237 of 237 tests pass |
| Regression 4 put back | 4 failed, 233 passed |
| Regression 5 put back | 4 failed, 233 passed |
| Regression 6 put back | 2 failed, 235 passed |

The failures below are copied from those runs.

---

### Regression 4: a fatal media error stopped loading

#### What broke

When the browser's video decoder fails, the next segment cannot be appended to the buffer and hls.js raises a fatal `mediaSourceRequiresReset` error. Issue #227 showed it on the demo live (`[FOV] [BigBuckBunny] FATAL mediaError: mediaSourceRequiresReset`): the player always started in the end, but sometimes only after more than 30 seconds.

By the time a fatal error reaches our handler, hls.js has already reset the MediaSource and called `stopLoad()`. Our handler then called `recoverMediaError()` a second time, which does not restart loading. The track's buffer stayed frozen (3.1 s in one run) while the player waits for 6 s of buffer on every track before starting. In our simulated decoder failures, the screen stayed on "Loading the live…" for more than 90 s.

Audio tracks had the same handler and no fallback at all when recovery failed.

#### Fix

Commit `aab0197` ("FIX: video init bug"), December 9, 2026. Video and audio tracks now share one function, `handleFatalHlsError()`:

- For `mediaSourceRequiresReset`, it does not reset again and only restarts loading.
- For other media errors, it calls `recoverMediaError()` and then restarts loading.
- If a second fatal media error happens less than 10 s after the previous one, it recreates the track's hls.js instance. A new `reloadAudioWrapper()` does this for audio tracks.

#### Tests that catch it

`describe('handleFatalHlsError')`. With the old handler put back, 4 of its 8 tests fail:

| Test | Failure with the old code |
| :--- | :--- |
| `restarts loading without resetting again when hls.js already reset the MediaSource` | `Expected spy hls.recoverMediaError not to have been called.`<br>`Expected spy hls.startLoad to have been called once. It was called 0 times.` |
| `recovers the media then restarts loading for other fatal media errors` | `Expected spy hls.startLoad to have been called.` |
| `reloads the wrapper when a second fatal media error follows a recent recovery` | `Expected spy reload to have been called once. It was called 0 times.` |
| `recovers in place again once the previous recovery is old enough` | `hls.startLoad` is never called |

---

### Regression 5: a track stuck in a gap before its buffer

#### What broke

This was the second cause of issue #227. After a MediaSource reset, even a non-fatal one, hls.js moves the playback position 0.6 to 3.4 s before the start of the reloaded segment. hls.js only skips this kind of gap while media is playing. Our player keeps every track paused until all tracks have enough buffer, so nothing moved the track out of the gap. It stayed stuck until hls.js jumped back to the live edge about 20 s later (log: `too far from the end of live sliding playlist`). That matches the delay reported in the issue.

#### Fix

Commit `aab0197` ("FIX: video init bug"), December 9, 2026. A new function, `skipLeadingBufferGaps()`, runs on every buffer check before playback starts. If a track's position is before its first buffered range, or between two buffered ranges, it is moved to the start of the next one.

#### Tests that catch it

`describe('skipLeadingBufferGaps')`. With gap skipping removed, 4 of its 5 tests fail. The fifth checks that tracks which are not stuck are left alone, so it passes either way.

| Test | Failure with the old code |
| :--- | :--- |
| `moves a paused track stuck before its first buffered range to the start of that range` | `Expected 23.7 to be 24.6.` |
| `jumps to the next range when the position sits in a hole between two ranges` | `Expected 36 to be 48.4.` |
| `also unblocks a track whose seek to an unbuffered position never completes` | `Expected 49.8 to be 52.2.` |
| `runs on every buffer check before playback starts` | `Expected 30.2 to be 30.8.` |

The last test runs the real buffer check loop (`startBufferCheck()`), not just the helper. It fails if the gap skipping is no longer called during start-up.

---

### Regression 6: "Reset layout" did not restore the layout shown on arrival

#### What broke

Found during manual testing. When a viewer saves a layout with 💾, that layout is shown when they come back to the stream. "Reset layout" ignored it and always applied the hard-coded default: the first track full size, the others small. A viewer with two small tracks saved got one large track and one small one after a reset.

There were two more bugs in the default layout:

- The original track order was computed but never applied, so after swapping two tracks, the wrong one became full size.
- With 3 or more tracks, the vertical position of the small tracks was computed from the wrong array, so they could overlap.

#### Fix

Commit `effe25b` ("FIX: layout reset was hard coded"), December 9, 2026. `resetLayout()` now re-applies the saved layout when there is one. It restores positions, sizes and order, and keeps the volumes the viewer set since then. Without a saved layout, it sorts the tracks back into their original order and stacks the small tracks one below the other.

#### Tests that catch it

`describe('resetLayout')`. With the old `resetLayout()` put back, both new tests fail:

| Test | Failure with the old code |
| :--- | :--- |
| `goes back to the saved layout shown on arrival instead of the default one` | Track 1 was placed at `(0, 0)` with size `889 × 500` (the default full-size layout) instead of the saved `(50, 50)`, `300 × 150`. Track 2 was at `(20, 20)` instead of `(600, 50)`. |
| `puts the tracks back in their original order when there is no saved layout` | `Expected $[0] = 'v3' to equal 'v1'.`<br>`Expected $[2] = 'v1' to equal 'v3'.` |

The second test also checks the vertical position of the third track, which covers the overlap bug.
