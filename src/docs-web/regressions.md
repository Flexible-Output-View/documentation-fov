# Regressions Caught by Tests

> **Last Updated:** December 9, 2026

This page documents regressions in the FOV web player (`web-fov/fov-angular`) and the automated tests that catch them. For each one it gives what broke, how and when it was found, the fix, and the test that fails if the bug comes back.

All tests listed here are in `fov-angular/src/app/components/fov-player/fov-player.component.spec.ts`. The three fixes and their tests were merged into `dev` with Pull Request [#234](https://github.com/Flexible-Output-View/web-fov/pull/234). The [Angular Tests](./continuous_integration.md#angular-tests) workflow runs them on every push that touches `fov-angular/**` and on every Pull Request to `main` or `dev`.

## Summary

| # | What broke | Found | Fix commit | Tests that catch it |
| :--- | :--- | :--- | :--- | :--- |
| 1 | A fatal media error stopped a track from loading. The player stayed on "Loading the live…" for 20 to 90+ s. | Issue [#227](https://github.com/Flexible-Output-View/web-fov/issues/227), fixed December 9, 2026 | `aab0197` | 4 tests in `handleFatalHlsError` |
| 2 | After a MediaSource reset, a paused track sat in a gap before its buffer and stayed stuck for about 20 s. | Issue [#227](https://github.com/Flexible-Output-View/web-fov/issues/227), fixed December 9, 2026 | `aab0197` | 4 tests in `skipLeadingBufferGaps` |
| 3 | "Reset layout" ignored the saved layout, put the tracks in the wrong order and could overlap small tracks. | Manual test, fixed December 9, 2026 | `effe25b` | 2 tests in `resetLayout` |

## How each test was checked

Each test was written alongside its fix. To prove that a test really catches its regression, we put the old, buggy code back into the fixed version of the component and ran the player test suite again with `ng test --include=src/app/components/fov-player/fov-player.component.spec.ts`. These runs were done on December 9, 2026.

| Code under test | Result |
| :--- | :--- |
| Fixed code (`effe25b`) | 237 of 237 tests pass |
| Regression 1 put back | 4 failed, 233 passed |
| Regression 2 put back | 4 failed, 233 passed |
| Regression 3 put back | 2 failed, 235 passed |

The failures below are copied from those runs.

---

## Regression 1: a fatal media error stopped loading

### What broke

When the browser's video decoder fails, the next segment cannot be appended to the buffer and hls.js raises a fatal `mediaSourceRequiresReset` error. Issue #227 showed it on the demo live (`[FOV] [BigBuckBunny] FATAL mediaError: mediaSourceRequiresReset`): the player always started in the end, but sometimes only after more than 30 seconds.

By the time a fatal error reaches our handler, hls.js has already reset the MediaSource and called `stopLoad()`. Our handler then called `recoverMediaError()` a second time, which does not restart loading. The track's buffer stayed frozen (3.1 s in one run) while the player waits for 6 s of buffer on every track before starting. In our simulated decoder failures, the screen stayed on "Loading the live…" for more than 90 s.

Audio tracks had the same handler and no fallback at all when recovery failed.

### Fix

Commit `aab0197` ("FIX: video init bug"), December 9, 2026. Video and audio tracks now share one function, `handleFatalHlsError()`:

- For `mediaSourceRequiresReset`, it does not reset again and only restarts loading.
- For other media errors, it calls `recoverMediaError()` and then restarts loading.
- If a second fatal media error happens less than 10 s after the previous one, it recreates the track's hls.js instance. A new `reloadAudioWrapper()` does this for audio tracks.

### Tests that catch it

`describe('handleFatalHlsError')`. With the old handler put back, 4 of its 8 tests fail:

| Test | Failure with the old code |
| :--- | :--- |
| `restarts loading without resetting again when hls.js already reset the MediaSource` | `Expected spy hls.recoverMediaError not to have been called.`<br>`Expected spy hls.startLoad to have been called once. It was called 0 times.` |
| `recovers the media then restarts loading for other fatal media errors` | `Expected spy hls.startLoad to have been called.` |
| `reloads the wrapper when a second fatal media error follows a recent recovery` | `Expected spy reload to have been called once. It was called 0 times.` |
| `recovers in place again once the previous recovery is old enough` | `hls.startLoad` is never called |

---

## Regression 2: a track stuck in a gap before its buffer

### What broke

This was the second cause of issue #227. After a MediaSource reset, even a non-fatal one, hls.js moves the playback position 0.6 to 3.4 s before the start of the reloaded segment. hls.js only skips this kind of gap while media is playing. Our player keeps every track paused until all tracks have enough buffer, so nothing moved the track out of the gap. It stayed stuck until hls.js jumped back to the live edge about 20 s later (log: `too far from the end of live sliding playlist`). That matches the delay reported in the issue.

### Fix

Commit `aab0197` ("FIX: video init bug"), December 9, 2026. A new function, `skipLeadingBufferGaps()`, runs on every buffer check before playback starts. If a track's position is before its first buffered range, or between two buffered ranges, it is moved to the start of the next one.

### Tests that catch it

`describe('skipLeadingBufferGaps')`. With gap skipping removed, 4 of its 5 tests fail. The fifth checks that tracks which are not stuck are left alone, so it passes either way.

| Test | Failure with the old code |
| :--- | :--- |
| `moves a paused track stuck before its first buffered range to the start of that range` | `Expected 23.7 to be 24.6.` |
| `jumps to the next range when the position sits in a hole between two ranges` | `Expected 36 to be 48.4.` |
| `also unblocks a track whose seek to an unbuffered position never completes` | `Expected 49.8 to be 52.2.` |
| `runs on every buffer check before playback starts` | `Expected 30.2 to be 30.8.` |

The last test runs the real buffer check loop (`startBufferCheck()`), not just the helper. It fails if the gap skipping is no longer called during start-up.

---

## Regression 3: "Reset layout" did not restore the layout shown on arrival

### What broke

Found during manual testing. When a viewer saves a layout with 💾, that layout is shown when they come back to the stream. "Reset layout" ignored it and always applied the hard-coded default: the first track full size, the others small. A viewer with two small tracks saved got one large track and one small one after a reset.

There were two more bugs in the default layout:

- The original track order was computed but never applied, so after swapping two tracks, the wrong one became full size.
- With 3 or more tracks, the vertical position of the small tracks was computed from the wrong array, so they could overlap.

### Fix

Commit `effe25b` ("FIX: layout reset was hard coded"), December 9, 2026. `resetLayout()` now re-applies the saved layout when there is one. It restores positions, sizes and order, and keeps the volumes the viewer set since then. Without a saved layout, it sorts the tracks back into their original order and stacks the small tracks one below the other.

### Tests that catch it

`describe('resetLayout')`. With the old `resetLayout()` put back, both new tests fail:

| Test | Failure with the old code |
| :--- | :--- |
| `goes back to the saved layout shown on arrival instead of the default one` | Track 1 was placed at `(0, 0)` with size `889 × 500` (the default full-size layout) instead of the saved `(50, 50)`, `300 × 150`. Track 2 was at `(20, 20)` instead of `(600, 50)`. |
| `puts the tracks back in their original order when there is no saved layout` | `Expected $[0] = 'v3' to equal 'v1'.`<br>`Expected $[2] = 'v1' to equal 'v3'.` |

The second test also checks the vertical position of the third track, which covers the overlap bug.
