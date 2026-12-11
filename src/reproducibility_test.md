# Reproducibility Test

> **Last Updated:** December 11, 2026

To check that our documentation is enough to install FOV, a person outside the project installed it on their own machine by following it. This page records how long it took, where they got stuck, and what we fixed in the documentation as a result.

## Test setup

| | |
| :--- | :--- |
| **Date** | December 11, 2026 |
| **Tester** | A friend of a team member. They are not part of the project and had never installed FOV. |
| **Machine** | The tester's own Linux computer. Docker, Docker Compose, Git and Flatpak were already installed. Nothing from FOV was on it: no copy of the repository, no Docker image, no `.env` file. |
| **Documentation used** | The [`readme.md`](https://github.com/Flexible-Output-View/web-fov/blob/main/readme.md) of `web-fov`, section "Quick Start", "Option 1: Docker Compose (Recommended)". Then the "Comment ça marche" page of the site that the tester had just deployed. |
| **Versions** | `web-fov`: branch `main`, the default branch. FOV Software: the latest release, [v1.3](https://github.com/Flexible-Output-View/obs-studio-fov/releases/tag/v1.3). |
| **Goal** | Deploy the web platform locally with Docker, open the site, then download, install and launch FOV Software from the site. |

## Video

The test was recorded:

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/ulva02WwL0g" title="FOV reproducibility test" frameborder="0" allow="encrypted-media; picture-in-picture" allowfullscreen></iframe>

If the video does not show, open it on YouTube: [FOV reproducibility test](https://youtu.be/ulva02WwL0g).

## Steps and result

| # | Step | What the tester did | Result |
| :--- | :--- | :--- | :--- |
| 1 | Get the code | Cloned `web-fov`, as shown in the readme | ✅ |
| 2 | Deploy the web platform | Ran the Docker Compose command from the readme | ⚠️ Blocked at first: the `.env` file was missing, and the readme does not mention it for Docker ([see below](#where-the-tester-got-stuck)). ✅ With a `.env` file at the root of the repository, the stack started. |
| 3 | Open the site | Opened `http://localhost:4200` | ✅ The home page of the site was displayed |
| 4 | Download FOV Software | Opened the "Comment ça marche" page of the site, then clicked "Linux" | ✅ The `.flatpak` package of the latest release was downloaded |
| 5 | Install and launch FOV Software | Installed the `.flatpak` package and launched the application | ✅ FOV Software started |

**Time:** about **5 minutes** in total, from cloning `web-fov` to FOV Software running. Most of this time is spent downloading the Docker images and the FOV Software package, so it depends on the internet connection.

## Where the tester got stuck

**The readme does not say that Docker needs a `.env` file.** To deploy with Docker, `.env.example` must first be copied to `.env` at the root of the repository. On the day of the test, "Option 1: Docker Compose" did not mention it:

```bash
# Clone repository
git clone <repo> && cd web-fov

# Start all services (backend, frontend, Postgres, demo stream, nginx)
docker-compose up --build
```

Only "Option 2: Manual Setup" had a `cp .env.example .env` step, for the backend.

**How they got past it:** they added a `.env` file with its values filled in (database password, JWT secret, Twitch credentials) at the root of the repository, and the stack started. This was the only step that blocked them.

## What we fixed as a result

We opened ticket **#231** (on our private GitHub project) and updated the readme of `web-fov` on 2 points:

1. **The `.env` file is needed with Docker too.** The Docker Compose option now says to copy `.env.example` to `.env` at the root of the repository before starting the stack.
2. **FOV Software and the web platform must be used in the same version.** The readme now says so, because they may not work correctly together otherwise.

## Limits of this test

- **The time depends on the machine and the connection.** Docker, Docker Compose, Git and Flatpak were already installed, so the 5 minutes do not include installing them. The rest is mostly downloads, so it varies with the connection speed.
- **Only Linux was tested** in this external test, done by a person who is not a member of the group.
- **The test stops once everything is installed and running**, which is what it was meant to check.
