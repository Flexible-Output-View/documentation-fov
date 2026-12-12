# Project FOV: Personalize Your Streaming Experience

> [!NOTE] In Short
> **FOV (Flexible Output View)** is a next-generation streaming solution designed to give viewers ultimate control over their viewing experience.

---

## What is FOV?
Have you ever watched a live stream where the music was too loud, the webcam was blocking the game, or the chat interface was in the way? Traditionally, viewers are stuck with whatever layout the streamer chooses.

**FOV** solves this by providing a multi-track streaming solution. Instead of receiving one flat video, viewers receive separate, **synchronized layers** (such as the game feed, webcam, and individual audio tracks) that they can independently control and arrange.


## Key Features for Viewers
Our platform delivers a modern streaming experience equipped with advanced interactive capabilities:

*   🎛️ **Custom Layouts:** Move, resize, or hide individual elements like the streamer's camera or chat window.
*   🔊 **Audio Mixing:** Adjust the volume of the game, background music, and the streamer's voice independently.
*   💾 **Personalized Settings:** Save your favorite layouts so you never have to reconfigure them manually.
*   🔄 **One-Click Reset:** Instantly return to the streamer's default layout whenever needed.

## Want to Try FOV?

Ready to dive in? Choose your path below:

*   💻 **Watching a Stream:** Experience the future of interactive viewing firsthand on our public demo instance at **[https://fovapp.live](https://fovapp.live)**.
*   📡 **Streaming to FOV:** Ready to broadcast? Follow our detailed **[User Guide](./user_guide.html)** to set up multi-track streaming.

---

## How It Works
Traditional streaming software flattens every element into a single video stream before broadcasting. FOV reimagines this pipeline:

1. 🎬 **Broadcasting:** Using a custom version of OBS Studio, the streamer transmits multiple isolated video and audio tracks simultaneously.
2. 🌐 **Delivery:** The FOV Backend ingests these tracks, synchronizes them dynamically, and converts them into optimized browser-ready streams.
3. 👀 **Viewing:** The FOV Web Platform receives these separate layers, empowering the viewer's browser to render and arrange them in real-time.

## The FOV Ecosystem
The project is built on three core pillars:

| Component | Description |
| :--- | :--- |
| **FOV Software** | A modified fork of OBS Studio, the world's leading streaming software optimized for multi-track isolation. |
| **Backend API** | The “brain” of the operation that manages users, categories, and the complex media pipelines required for multi-track delivery. |
| **Angular Frontend** | An intuitive website where spectators discover content and interact with the player. |

## Advanced Technical Architecture
*   ⚙️ **Custom OBS Integration:** Built on a modified C/C++ OBS fork featuring a custom output module that packages and transmits isolated tracks via the SRT protocol.
*   ⚡ **Backend Processing Pipeline:** Dynamically synchronizes incoming streams and converts them into segments for robust cross-browser playback.
*   📐 **Angular Web Platform:** A responsive, component-driven frontend providing a real-time interactive player for full layer customization.

## Performance Metrics & Targets
*   ⏱️ **Ultra-Low Latency:** Optimized for an inter-track synchronization delay under 50 ms and an overall viewer latency of ~5 seconds.
*   🌱 **Resource Optimization:** Implements advanced backend performance tuning to minimize CPU, memory, and bandwidth consumption.
*   🛡️ **Quality Assurance:** Backed by automated GitHub Actions CI/CD pipelines running unit tests, static code analysis, and multi-platform builds.

## What FOV Does Not Do

FOV is a student project, not a finished service. Before you use it, you should know that:

*   **You cannot stream with standard OBS Studio.** It sends one mixed video. FOV needs separate tracks, so streamers must use FOV Software.
*   **Streams are live only.** The website has no replay and no recording: the video files are deleted when the stream ends. Streamers can [record on their own computer](./user_guide/multitrack_recording.md).
*   **Chat messages are not saved.** A viewer who arrives later does not see the earlier ones, and there are no moderation tools.
*   **The video quality is not adapted to each viewer.** Viewers receive every track as the streamer sent it, so a slow connection can struggle with several tracks.
*   **It is not built for large audiences.** Everything runs on one server, with 12 streams at most at the same time. [fovapp.live](https://fovapp.live) is a demo.
*   **It is not instant.** Viewers are about 5 seconds behind the streamer.
*   **Live streams stop if the backend restarts.** The streamer has to start again ([issue #112](https://github.com/Flexible-Output-View/web-fov/issues/112)).
*   **The website is in French only** for now ([issue #64](https://github.com/Flexible-Output-View/web-fov/issues/64)).
*   **The applications are not signed**, so Windows and macOS show a warning when you install them. Macs with an Intel processor are not supported.

The problems we know about are listed in our [technical debt log](./code_quality.md#3-technical-debt-log).

---

## Documentation
This repository contains the complete documentation for the FOV project.

> [!TIP] Want to contribute?
> Please check out the pinned [GitHub discussion](https://github.com/orgs/Flexible-Output-View/discussions) on our organization's page and [our contribution guidelines](./contributing.md) to get started!

## Frequently Asked Questions (Q&A)

*   ❓ **What is fovapp.live for?**
    *   [fovapp.live](https://fovapp.live) is provided primarily as a **demo environment** to showcase project capabilities. It does not have the server capacity to operate as a full-scale, Twitch-sized production platform. Please use it responsibly, respect applicable laws, and avoid abusive or unauthorized behavior.

*   🎓 **What is the context of this project?**
    *   This project is developed as part of the **EPITECH EIP** curriculum for **Promo 2027, Toulouse, France**.

*   🐛 **Where should I report bugs or request features?**
    *   You can open an issue on the relevant repository or head over to our [GitHub Discussions](https://github.com/orgs/Flexible-Output-View/discussions) page.

*   📦 **Can I use or deploy FOV?**
    *   Yes! You are free to use, fork, modify, and deploy FOV, provided you adhere to the project's licenses: our web stack is licensed under **MIT**, and the OBS fork (`obs-studio-fov`) is licensed under **GPL-2.0-or-later** (requiring any distributed modifications or forks to remain open-source under GPL terms, with source code). See [Licenses and ownership](#licenses-and-ownership) below.

## Licenses and ownership

FOV is three repositories, each with its own license and copyright holders:

| Component | Copyright holders | License |
| :--- | :--- | :--- |
| Web stack (`web-fov`) | Copyright (c) 2025 Lucas Loustalot (`LICENSE` file); team contributions are distributed under the same license | MIT |
| OBS fork (`obs-studio-fov`) | Upstream OBS contributors for the upstream code (per file, e.g. `libobs/obs.c`); The FOV Team for the FOV modifications (`flexible-output-view` plugin, `FOVSystem`) | GPL-2.0-or-later |
| This documentation (`documentation-fov`) | The FOV documentation contributors | CC BY-SA 4.0 |

In short:

- **MIT** allows use, modification, distribution and sale, including in proprietary products, as long as the copyright and license notices are kept. It grants no warranty.
- **GPL-2.0-or-later** allows the same, but any distributed modified version of the fork must remain under GPL terms with its source code available; you may choose GPL version 2 or any later version for the code it covers. You may not distribute a modified fork under a closed-source license.
- **CC BY-SA 4.0** allows copying and adapting this documentation, including commercially, with attribution; adaptations must be shared under the same license.

Third-party dependencies keep their own licenses and authors. The verified inventories are in [`web-fov`: `DOCUMENTS/licenses-compatibility.md`](https://github.com/Flexible-Output-View/web-fov/blob/dev/DOCUMENTS/licenses-compatibility.md) (web dependencies) and [`obs-studio-fov`: `docs/licenses.md`](https://github.com/Flexible-Output-View/obs-studio-fov/blob/dev/docs/licenses.md) (fork dependencies).

## Showcase

![FOV Software interface showing a scene with two media sources](./fov-software-showcase.png)
*Using FOV Software (our custom OBS fork) to stream a multi-track scene.*

![FOV Web Platform interface on fovapp.live](./fov-web-showcase.png)
*Watching the live stream and freely moving/resizing individual video tracks on fovapp.live.*
