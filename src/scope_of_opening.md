# Scope of Opening

> **Last Updated:** December 13, 2026

This page says what is open in FOV, what stays closed, and why.

## Our choice

**The whole project is open source:** the streaming software, the website, its backend and the documentation. We did not open only one component, and there is no paid or private version of FOV.

## What is open

| Repository | What it contains | License |
| :--- | :--- | :--- |
| [`obs-studio-fov`](https://github.com/Flexible-Output-View/obs-studio-fov) | FOV Software, our fork of OBS Studio that sends several video and audio tracks | [GPL-2.0-or-later](https://github.com/Flexible-Output-View/obs-studio-fov/blob/master/COPYING) |
| [`web-fov`](https://github.com/Flexible-Output-View/web-fov) | The website, the multi-track player, the backend, and the Docker files to run everything | [MIT](https://github.com/Flexible-Output-View/web-fov/blob/main/LICENSE) |
| [`documentation-fov`](https://github.com/Flexible-Output-View/documentation-fov) | This documentation | [CC BY-SA 4.0](https://github.com/Flexible-Output-View/documentation-fov/blob/main/LICENSE) |

We also keep a public fork of [`moq`](https://github.com/Flexible-Output-View/moq), made for our [Media Over QUIC experiment](./r&d-benchmarks/media%20over%20quic/index.html). It is not needed to run FOV.

## Why we opened everything

### FOV Software: we build on OBS Studio

FOV Software is a fork of OBS Studio, which is released under GPL-2.0-or-later (version 2 of the GPL, or any later version). This license requires anyone who distributes a modified version to share its source code under the same license. So we keep the license of OBS, and a closed version was not an option.

It is also fair: we build on the work of the OBS community, and anyone can reuse ours in return.

### Web platform: a community project first

Here, nothing forced us to open the code: the website and the backend are our own work. We chose to, because FOV is a community project before being a product:

- **Anyone can host their own FOV.** Streamers and communities do not depend on our server.
- **Both halves are needed.** FOV Software sends separate tracks, and the web platform receives and displays them. Opening only one would leave people with half a project.
- **The project can continue without us.** We will probably not maintain FOV actively after February 2027 (see [What's Next](./whats_next.md)). Open code lets others take over.

We chose the MIT license because it is simple and sets few conditions. Anyone can use, modify and even sell the code, as long as they keep the copyright and license notice. We accept that someone could build a closed product from it.

### Documentation

Anyone can correct, translate or adapt it, as long as they credit FOV and share their version under the same license.

## What stays closed

None of this is needed to install, use or modify FOV.

| What | Why |
| :--- | :--- |
| **Passwords and keys** (database, JWT secret, Twitch credentials) | Publishing them would give access to our servers and accounts. Anyone who hosts FOV sets their own in a `.env` file, from the public `.env.example`. |
| **Access to our servers**, including the demo [fovapp.live](https://fovapp.live) | Only the team manages them. The demo shows the project and is not a service sized for everyone. |
| **User data of the demo** (accounts, messages) | It belongs to the users, not to the project. |
| **Our internal project board** | It is tied to our work at Epitech. The [Roadmap](./roadmap.md) is public and says what is planned. |

## What you can contribute to

Open code does not mean that every change is accepted. The full rules are in the [Contribution Guidelines](./contributing.md#what-will-and-wont-be-accepted).

**Open to proposals:** bug fixes, tests, performance, accessibility, translations, documentation, and new features that fit the goals of FOV.

**The team keeps the final decision on:**

| What | Why |
| :--- | :--- |
| **The architecture**, such as how tracks are sent, received and synchronized | FOV Software and the web platform must keep working together. Please discuss large changes with us first in [GitHub Discussions](https://github.com/orgs/Flexible-Output-View/discussions). |
| **The roadmap and releases** | Both parts are released in the same version, and we commit to dates for our EIP. |
| **What is merged into `dev` and `main` / `master`** | A team member reviews every Pull Request, because these branches are deployed or released. |

If you want to go in another direction, you can fork FOV: the licenses allow it.
