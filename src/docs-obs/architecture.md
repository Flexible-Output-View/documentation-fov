# FOV Software Architecture

> **Last Updated**: December 18, 2026

## High-Level Architecture Overview

Traditional OBS Studio collapses all active layers, captures, and audio inputs down into a single flattened canvas and one composite audio master track.

Our fork preserves upstream OBS for everything else while adding a multi-track layer so streamers can publish independent video and audio tracks in one SRT stream for `web-fov`.

- **`FOVSystem`:** Manages multi-track encoder creation, encoder grouping, and video/audio source binding for our multi-track use case, keeping separate `fov` (streaming) and `fovRecording` (local multi-track recording) instances so live streams and recordings do not collide.

- **`FOVService`:** Interacts with the FOV backend API over HTTP to register and stop streams triggering backend ingestion and receiving back the SRT ingest URL.

- **Modified `ffmpeg_mpegts_muxer`:** Extends OBS's MPEG-TS output to carry multiple video and audio tracks instead of a single stream, receiving the SRT destination from `FOVService` rather than a static settings URL and expecting the track layout described for the session.

- **Frontend & UI Integration:** Wires `FOVSystem` into `SimpleOutput` and `AdvancedOutput`, collects the backend URL and stream key in the UI when FOV is selected, adapts encoder/track settings controls to FOV's global vs. per-track model, enforces `FOVUIGuards()` while live, and surfaces backend/service errors through the frontend popup bridge (`OBSStudioAPI::fov_show_error_popup` / `OBSBasic::fov_show_error`).

```mermaid
flowchart LR
    subgraph External["FOV Web Stack"]
        API[("FOV Backend API")]
        SRT[("SRT Ingest")]
    end

    subgraph Core["Core"]
        libOBS["libOBS (views, mixers, encoder group)"]
    end

    subgraph Plugins["Plugins"]
        Service["FOVService"]
        Output["Modified MPEG-TS Output (ffmpeg_mpegts_muxer)"]
    end

    subgraph Frontend["Frontend"]
        FOVSys["FOVSystem (streaming and recording)"]
        Simple["SimpleOutput"]
        Advanced["AdvancedOutput"]
    end

    Simple -->|initSystem, syncSources| FOVSys
    Advanced -->|initSystem, syncSources| FOVSys
    FOVSys <-->|sources, views, encoders| libOBS
    FOVSys -->|set_video_encoder2, audio_encoder| Output
    FOVSys -->|track counts and names| Service

    libOBS -->|encoded packets| Output

    Service <-->|HTTP Requests:
    POST /ffmpeg/register and /stop| API
    Service -->|Ingest URL / srtUrl| Output
    Output -->|MPEG-TS over SRT| SRT
```

## Technical Pipeline Breakdown

### Video Architecture

When a video source is added (`addSourceInternal`) or synchronized (`syncSources`), `FOVSystem` provisions a `VideoTrack` node:

1. **View Context Allocation:** Creates an `OBSView` (`obs_view_create()`), sets slot `0` to the source, and allocates a dedicated `video_t` context via `obs_view_add2(view, &ovi)` decoupled from the main program canvas.

2. **Resolution & Color Defaults:** Aligns `output_width`, `output_height`, `base_width`, and `base_height` with `OUT_ALIGN(x, 16)`, defaulting `fps_num`/`fps_den` to `30/1` and `VIDEO_CS_DEFAULT` to `VIDEO_CS_709` when unset.

3. **Encoder Lifecycle & Grouping:** Instantiates a per-track video encoder (`obs_x264` by default), updates settings via `obs_encoder_update`, groups tracks in a newly created `OBSEncoderGroup`, and binds them to `ffmpegMpegtsMuxerOutput` with `obs_output_set_video_encoder2`.

### Audio Architecture

`FOVSystem` manages audio pipelines through `AudioTrack` entries stored in `audioTracks`:

1. **Initial Mixer Assignment:** Clamps `registeredMixes` to `0..5`, calls `obs_source_set_audio_mixers(rawSource, 1 << clampedMix)`, and creates the audio encoder (`ffmpeg_aac` by default) for that mixer index.

2. **Runtime Refresh Behavior:** `refreshAudioSettings` and `changeEncoderType` read `obs_source_get_audio_mixers(source)` and select the first set bit via `GetFirstMixerIndex` (returning `0` if none are set), meaning mixer changes can take effect on encoder recreation.

3. **Transport Stream Layout:** In `obs-ffmpeg-mpegts.c`, `init_streams` allocates `data->video[0..num_video_tracks-1]` and `data->audio_infos[0..num_audio_streams-1]` as separate `AVStream` entries (`stream->id = nb_streams - 1`), attaches headers via `get_video_headers` / `get_audio_headers`, and writes interleaved packets in `write_thread` using `av_interleaved_write_frame`.

## Backend Signaling & Service Layer (`FOVService`)

`FOVService` registers as the `"fov_service"` OBS service targeting `"ffmpeg_mpegts_muxer"` with protocol `"SRT"` (advertised codecs: `h264` video; `opus`, `aac` audio).

- **Endpoints & Payloads**
  - Registration route: `POST /ffmpeg/register`, sending `streamId`, `tracks`, `videoTrackNames`, `audioTracks`, `audioTrackNames` as JSON.

  - Teardown route: `POST /ffmpeg/stop`, sending `streamId` during cleanup or deactivation.

- **HTTP Client & Validation**
  - Uses `SimpleCurlRequest` (`curl_wrapper.hpp`) with a 3-second timeout and regex URL validation (`checkURL`).

  - Expects HTTP `200` with a string `srtUrl` validated against `srt://`; reuses a cached `srtURL` on HTTP `409` if present, or releases a stale session if uncached.

- **Error Popups in the UI**
  - Stock OBS services do not have a built-in frontend error popup hook. FOV bridges this through `fov_show_error_popup(const char *errorMSG)` (declared in `OBSStudioAPI.hpp`), which delegates to `OBSBasic::fov_show_error(const char *error)`.

## Modified MPEG-TS Output (`obs-ffmpeg-mpegts.c`)

- **Dynamic Track Discovery:** `ffmpeg_mpegts_data_init` counts video encoders via `obs_output_get_video_encoder2` (minimum `1`) and reads `config->audio_mix_count`.

- **Per-Track Stream & Header Setup:** `create_video_stream` reads `keyint_sec` and `video_output_info` per encoder slot, while `create_audio_stream` configures per-track bitrates and channel layouts.

- **Custom Transport & Threading:** Opens SRT via `libsrt_open` with custom `AVIOContext` write callbacks, queues copied `AVPacket`s in `mpegts_write_packet` with `rescale_ts2`, and drains them on `write_thread`.

## Frontend Output Integration (`SimpleOutput` & `AdvancedOutput`)

Both output handlers integrate FOV through `checkIsFOV(service)`, `isFOVMultitrackRecAvailable`, and two `FOVSystem` members (`fov` and `fovRecording`):

| Aspect                         | `SimpleOutput`                                                                                                               | `AdvancedOutput`                                                                                                                                                |
| :----------------------------- | :--------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Streaming init & sync**      | Calls `fov.initSystem(streamOutput)` and `fov.syncSources()` on FOV start; clears reconnect retries (`0, 0`)                 | Sets service on `streamOutput`, then calls `fov.initSystem(streamOutput)`, `fov.syncSources()`, and clears reconnect retries (`0, 0`)                           |
| **Encoder setting updates**    | Broadcasts `videoSettings` and `audioSettings` to all tracks in `Update()`                                                   | Updates global video settings in `UpdateStreamSettings()`, plus per-index `streamEncoder<i>.json` files and per-track audio settings in `UpdateAudioSettings()` |
| **Multi-track recording gate** | Checks `SimpleOutput.fovMultiTrackRec` and `isFOVMultitrackRecAvailable` (`hybrid_mp4` / `hybrid_mov`) in `StartRecording()` | Checks `AdvOut.fovMultiTrackRec` and `isFOVMultitrackRecAvailable` (`hybrid_mp4` / `hybrid_mov`) in `StartRecording()`                                          |
| **Teardown & failure cleanup** | Clears `fov` / `fovRecording` in destructor; calls `fov.clearSources()` if streaming start fails                             | Clears `fov` / `fovRecording` in destructor; calls `fov.clearSources()` if streaming start fails                                                                |

## UI Guards & Non-FOV Behavior

Because FOV binds each active video source to its own `OBSView` / encoder and coordinates track lists with the backend registration contract, mutating scene/source/transition state mid-stream would desynchronize encoder groups and registered track metadata.

- **Guard Entry Point:** `OBSBasic::FOVUIGuards()` (declared in `OBSBasic.hpp`, implemented in `OBSBasic_Scenes.cpp` and invoked from streaming, preview, transition, scene-item, and main-control paths) blocks scene, source, transition, and setting changes while a FOV stream is live.

- **No-Op Contract:** `checkIsFOV()` and `FOVUIGuards()` must remain no-ops for non-FOV services so upstream OBS behavior is unchanged when `fov_service` is not active.

- **Independent Instances:** Streaming (`fov`) and local multi-track recording (`fovRecording`) stay isolated to avoid stream-vs-recording conflicts and lock-ordering deadlocks.

## Track Configuration Model (Global vs. Per-Track)

FOV supports two configuration scopes for track bitrates and encoder settings depending on the output mode and UI toggles:

- **Global Track Configuration (Always in Simple/Basic Output, Optional in Advanced Output):**
  - All active video tracks share the same bitrate and encoder settings (`FOV` config key `VideoTrackSettingsUseGlobal`, defaulting to `true`).

  - In `SimpleOutput`, streaming video/audio bitrates (`VBitrate`, `ABitrate`) and encoders (`StreamEncoder`, `StreamAudioEncoder`) apply uniformly across tracks.

  - In `AdvancedOutput`, enabling global mode disables `advOutVTrackSelect`, loads `streamEncoder.json` into `streamEncoderProps`, and on save writes `streamEncoder.json` while fanning out the settings to `streamEncoder0.json` through `streamEncoder<MAX_OUTPUT_VIDEO_ENCODERS-1>.json`.

- **Per-Track Configuration (Advanced Output Only):**
  - Users can opt out of global video settings via `FOVCustomTrackSettings` (`VideoTrackSettingsUseGlobal = false`) and pick a target video track with `advOutVTrackSelect` (`VideoTrackSettingsSelect`).

  - Each video track's encoder properties are loaded from and persisted to its own profile file (`streamEncoder<i>.json`), allowing per-track bitrate, rate control, GOP/keyframe, and codec tuning.

  - Audio tracks in `AdvancedOutput` expose per-track bitrates (`AdvOut` `Track1Bitrate`–`Track6Bitrate`, constrained by encoder bitrate tables and capped at 320 kbps when surround is disabled), while track names (`Track1Name`–`Track6Name`) are locked in the UI and mirrored from the active `audioSources` names when FOV is selected.

- **UI Constraints When `fov_service` Is Active:**
  - `OBSBasicSettings::updateFOVSpecificUI()` hides rescale/downscale controls, `advStreamTrackWidget`, and replay buffer controls so output geometry and track selection stay aligned with the multi-track pipeline.

## Profile Configuration Changes (`basic.ini` & Encoder Profiles)

In the config, FOV adds a dedicated `[FOV]` section to `basic.ini` and stores encoder overrides alongside the profile in JSON files:

- **`[FOV]` Section in `basic.ini`:**
  - `VideoTrackSettingsUseGlobal=true`: Controls whether video tracks share global encoder settings or use per-track overrides in Advanced Output.

  - `StreamEncoderSettingsSelect=1`: Tracks the active encoder settings preset/selection index in the UI.

  - `VideoTrackSettingsSelect=-1`: Stores the selected per-track video index (`-1` when no individual track override is selected).

- **Encoder Override Files (`streamEncoder*.json`):**
  - `streamEncoder.json`: Global/default stream encoder override file.

  - `streamEncoder0.json`–`streamEncoder9.json`: Per-track encoder override files (e.g., `streamEncoder1.json` containing `{"bitrate":3000}`), plus `streamEncoder-1.json` as a fallback/sentinel slot.
