# Deployment Guide

> **Last Updated:** December 13, 2026

This guide outlines how to deploy the web application stack using your preferred architecture. Choose the method that best fits your environment, whether you prefer building from source, utilizing pre-built container images via GitHub Packages (GHCR), or running natively without Docker.

---

## Choose Your Deployment Approach

1. **[Docker Compose (Recommended)](#method-1-docker-compose-deployment):** The easiest way to run the full multi-container stack (`backend`, `frontend`, `nginx`, `fov-db`, and `demo`). Ideal for most homelabbers and standard deployments.
2. **[Standalone Docker CLI](#method-2-standalone-docker-cli-deployment):** Run individual `docker run` commands within a custom network. Best for users who want granular control over each container without Compose.
3. **[Native / Bare Metal](#method-3-native--bare-metal-deployment):** Run the application directly on your host machine's OS without containerization.

---

## Prerequisites

Before you begin, ensure your host machine is prepared:

* **Docker & Docker Compose:** Must be installed on your system. [Official Installation Guide](https://docs.docker.com/engine/install/).
* **Git:** Required only if you plan to clone the repository and build from source.
* **Environment Configuration:** See the [Environment Variables Reference](#environment-variables-reference) for required values.

---

## Method 1: Docker Compose Deployment

This method uses Docker Compose to spin up the Database (`fov-db`), Backend (`backend`), Angular Frontend (`frontend`), Reverse Proxy (`nginx`), and Demo Stream Publisher (`demo`) simultaneously with dependency healthchecks.

### Option A: Build from Source (Local Repository)

Use this option if you have cloned the repository and want to build the images locally.

1. **Set up your environment variables:**

```bash
cp .env.example .env
```

*Open the `.env` file and customize the values (passwords, JWT secrets, demo credentials, etc.).*

2. **Create media directories and assign permissions:**

```bash
mkdir -p ./backend/media/hls
chmod -R 777 ./backend/media
```

3. **Build and start the stack:**

```bash
docker compose up -d --build
```

> [!TIP]
> You can also use the provided local script: `./deploy-local.sh`

### Option B: Use Pre-Built Images (GHCR)

Use this option to run FOV without cloning the repository or building anything. The demo stream is not included: it is built from the repository, so it only comes with Option A.

1. **Create a folder and download the configuration files:**

```bash
mkdir fov && cd fov
BASE=https://raw.githubusercontent.com/Flexible-Output-View/web-fov/main
curl -fsSL -O $BASE/nginx.conf.template -O $BASE/fovwebdb.sql
curl -fsSL -o .env $BASE/.env.example
```

`nginx.conf.template` routes the website, `/api` and `/socket.io/`. `fovwebdb.sql` creates the database at the first start.

2. **Open `.env` and set your values** (see the [reference](#environment-variables-reference)). `DB_PASSWORD` and `JWT_SECRET` are required.
3. **Create the media directory and assign permissions:**

```bash
mkdir -p ./backend/media/hls
chmod -R 777 ./backend/media
```

4. **Create the Docker Compose file:**
Create a file named `docker-compose.yml` and paste the following configuration:

```yaml
services:
  backend:
    image: ghcr.io/flexible-output-view/fov-backend:main
    restart: unless-stopped
    volumes:
      - ./backend/media:/var/media:z
    ports:
      - "9999-10010:9999-10010"
      - "9999-10010:9999-10010/udp" # SRT
    networks:
      - frontend
      - backend
    depends_on:
      fov-db:
        condition: service_healthy
    healthcheck:
      test:
        - CMD-SHELL
        - >
          node -e "const http = require('http');
          http.get('http://127.0.0.1:' + (process.env.PORT || 4000) + '/api/health', (res) => {
            process.exit(res.statusCode === 200 ? 0 : 1);
          }).on('error', () => process.exit(1));"
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 15s
    environment:
      - PORT=4000
      - DB_HOST=fov-db
      - DB_PORT=5432
      - DB_USER=root
      - SRT_PORT=9999
      - DB_PASSWORD=${DB_PASSWORD}
      - DB_NAME=fovwebdb
      - FFMPEG_PATH=/usr/bin/ffmpeg
      - MEDIA_ROOT=/var/media
      - SRT_URL=${SRT_URL}
      - TWITCH_ID=${TWITCH_ID}
      - TWITCH_SECRET=${TWITCH_SECRET}
      - JWT_SECRET=${JWT_SECRET}
      - JWT_EXPIRES_IN=${JWT_EXPIRES_IN}
      - MAX_TRACKS=${MAX_TRACKS:-16}
      - LOG_LEVEL=${LOG_LEVEL:-info}

  frontend:
    image: ghcr.io/flexible-output-view/fov-frontend:main
    restart: unless-stopped
    depends_on:
      backend:
        condition: service_healthy
    networks:
      - frontend
    healthcheck:
      test:
        - CMD-SHELL
        - >
          node -e "const http = require('http');
          http.get('http://127.0.0.1:4200/', (res) => {
            process.exit(res.statusCode >= 200 && res.statusCode < 500 ? 0 : 1);
          }).on('error', () => process.exit(1));"
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 10s

  fov-db:
    image: postgres:18-bookworm
    restart: unless-stopped
    volumes:
      - fov-db:/var/lib/postgresql
      - ./fovwebdb.sql:/docker-entrypoint-initdb.d/init.sql:z
    networks:
      - backend
    healthcheck:
      test: [ "CMD-SHELL", "pg_isready -U root -d fovwebdb" ]
      interval: 10s
      timeout: 5s
      retries: 10
    environment:
      POSTGRES_DB: fovwebdb
      POSTGRES_USER: root
      POSTGRES_PASSWORD: ${DB_PASSWORD}

  nginx:
    image: nginx:1.31.10-alpine
    restart: unless-stopped
    depends_on:
      backend:
        condition: service_healthy
      frontend:
        condition: service_healthy
    ports:
      - "4200:80"
    volumes:
      - ./nginx.conf.template:/etc/nginx/templates/default.conf.template:ro,z
    networks:
      - frontend
    healthcheck:
      test: [ "CMD-SHELL", "wget -qO- http://127.0.0.1:80/ > /dev/null || exit 1" ]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 10s

networks:
  frontend:
  backend:
    internal: true

volumes:
  fov-db:
```

5. **Pull the images and start the stack:**

```bash
docker compose pull
docker compose up -d
```

### Local Endpoints Overview

Once the stack is running on default settings, traffic is exposed via `nginx` on port `4200` and SRT ports on `9999-10010`:

* **Frontend Web App:** `http://localhost:4200`
* **Backend API & Socket.IO:** `http://localhost:4200/api` and `http://localhost:4200/socket.io/` (proxied by `nginx` to `backend:4000`)
* **Stream Ingest (SRT):** Ports `9999-10010` (TCP/UDP)
* **Database (`fov-db`):** Internal to the `backend` Docker network by default (not bound to a host port unless overridden)

> [!WARNING]
> Default configurations bind `nginx` (`4200`) and SRT ingest (`9999-10010`) directly to your host machine. This is **not** recommended for public-facing production environments. See the Production Guide below.

---

## Method 2: Standalone Docker CLI Deployment

If you prefer to manage containers manually without Docker Compose, follow these steps to isolate the stack on a custom bridge network.

**1. Create a custom network:**

```bash
docker network create fov-network
```

**2. Download the configuration files and create the media directory:**

```bash
BASE=https://raw.githubusercontent.com/Flexible-Output-View/web-fov/main
curl -fsSL -O $BASE/nginx.conf.template -O $BASE/fovwebdb.sql
mkdir -p ./backend/media/hls && chmod -R 777 ./backend/media
```

**3. Deploy the Database:**

```bash
docker run -d \
  --name fov-db \
  --network fov-network \
  -v fov-db:/var/lib/postgresql \
  -v $(pwd)/fovwebdb.sql:/docker-entrypoint-initdb.d/init.sql \
  -e POSTGRES_DB=fovwebdb \
  -e POSTGRES_USER=root \
  -e POSTGRES_PASSWORD=your_secure_db_password_here \
  postgres:18-bookworm
```

**4. Deploy the Backend** (it restarts by itself until the database is ready):

```bash
docker run -d \
  --name backend \
  --restart unless-stopped \
  --network fov-network \
  -p 9999-10010:9999-10010 \
  -p 9999-10010:9999-10010/udp \
  -v $(pwd)/backend/media:/var/media \
  -e PORT=4000 \
  -e DB_HOST=fov-db \
  -e DB_PORT=5432 \
  -e DB_USER=root \
  -e DB_PASSWORD=your_secure_db_password_here \
  -e DB_NAME=fovwebdb \
  -e FFMPEG_PATH=/usr/bin/ffmpeg \
  -e MEDIA_ROOT=/var/media \
  -e SRT_PORT=9999 \
  -e SRT_URL=127.0.0.1 \
  -e JWT_SECRET=your_jwt_secret_here \
  -e JWT_EXPIRES_IN=7d \
  ghcr.io/flexible-output-view/fov-backend:main
```

**5. Deploy the Frontend:**

```bash
docker run -d \
  --name frontend \
  --network fov-network \
  ghcr.io/flexible-output-view/fov-frontend:main
```

**6. Deploy Nginx Reverse Proxy** (the `backend` and `frontend` names must not change, `nginx.conf.template` uses them):

```bash
docker run -d \
  --name nginx \
  --network fov-network \
  -p 4200:80 \
  -v $(pwd)/nginx.conf.template:/etc/nginx/templates/default.conf.template:ro \
  nginx:1.31.10-alpine
```

The website is on `http://localhost:4200`.

---

## Method 3: Native / Bare Metal Deployment

To run the application directly on your host operating system (without Docker):

* **On a server:** follow [Without Docker](./docs-backend/DEPLOYMENT.md#without-docker) for the database, the backend and nginx, and the [frontend deployment guide](./docs-frontend/DEPLOYMENT.md) to build the website.
* **On your machine, to develop:** follow [Run the Website Without Docker](./docs-backend/DEVELOPMENT.md#run-the-website-without-docker).
* **Running the Tests:** See [Running the Tests](./running_tests.md) for the backend and frontend test suites.

---

## Production Deployment (Nginx Proxy Manager)

For production environments, the application stack can sit behind an external reverse proxy like **Nginx Proxy Manager (NPM)**. This secures traffic over standard HTTP/HTTPS ports (`80`/`443`) and safely hides internal ports from the public internet.

> [!IMPORTANT] Hardware & Bandwidth Considerations
> **High Network Bandwidth:** Ingesting live video feeds and serving HLS chunks consumes massive inbound and outbound data.
>
> **Compute Limits:** Every active live stream spawns a dedicated FFmpeg process. Provision your server's CPU accordingly based on your expected concurrent streams.

**1. Create a shared external network:**

```bash
docker network create nginx-proxy-network
```

**2. Deploy Nginx Proxy Manager:**
Deploy this NPM stack connected to the shared network:

```yaml
services:
  app:
    image: 'jc21/nginx-proxy-manager:2.15.1'
    restart: unless-stopped
    ports:
      - '80:80'   # Public HTTP
      - '443:443' # Public HTTPS
      - '81:81'   # Admin Panel
    environment:
      TZ: "Europe/Paris"
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
    networks:
      - nginx-proxy-network

networks:
  nginx-proxy-network:
    external: true
```

**3. Use the Production Override File (`docker-compose.prod.yml`):**
This file is in the repository. It removes the public port of `nginx`, and connects `nginx` to `nginx-proxy-network`:

```yaml
services:
  nginx:
    ports: !override []
    networks:
      - frontend
      - nginx-proxy-network

  backend:
    ports: !override
      - "0.0.0.0:9999-10010:9999-10010"
      - "0.0.0.0:9999-10010:9999-10010/udp"

  fov-db:
    ports: !override
      - "127.0.0.1:5432:5432"

networks:
  nginx-proxy-network:
    external: true
```

**4. Deploy the application with production overrides:**
Update your `.env` file with production domain names, then start the stack:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
```

**5. Configure Proxy Hosts in NPM:**
Log into NPM (port `81`) and forward your domain to the host `nginx`, port `80`. Enable **Websockets Support** (needed by the chat) and **Force SSL**.

(Note: Stream ingestion ports `9999-10010` bypass the proxy and remain publicly accessible for your SRT streaming sources).

---

## Appendix: Architecture & Configuration Reference

### Container Healthchecks & Startup Ordering

The stack uses healthchecks and `condition: service_healthy` dependencies so downstream services wait until upstream services are ready:

| Service | Probe / Command | Interval | Timeout | Retries | Start Period | Dependents Waiting (`service_healthy`) |
| --- | --- | --- | --- | --- | --- | --- |
| `fov-db` | `pg_isready -U root -d fovwebdb` | `10s` | `5s` | `10` | — | `backend` |
| `backend` | `node` HTTP `GET` to `http://127.0.0.1:4000/api/health` (expects status `200`, so the database must answer too) | `10s` | `5s` | `10` | `15s` | `frontend`, `demo`, `nginx` |
| `frontend` | `node` HTTP `GET` to `http://127.0.0.1:4200/` (expects status `< 500`) | `10s` | `5s` | `10` | `10s` | `demo`, `nginx` |
| `nginx` | `wget -qO- http://127.0.0.1:80/` | `10s` | `5s` | `10` | `10s` | — |
| `demo` | None configured (waits for `backend` and `frontend` to become healthy) | — | — | — | — | — |

### Environment Variables Reference

These variables are defined in `.env` and referenced across the stack:

| Variable | Description | Default / Example |
| --- | --- | --- |
| `DB_PASSWORD` | Secure root password for PostgreSQL (`POSTGRES_PASSWORD` / `DB_PASSWORD`). | `your_secure_db_password_here` |
| `SRT_URL` | Endpoint hostname or IP for SRT video streaming endpoints. | `127.0.0.1` |
| `JWT_SECRET` | Secret key for generating JSON Web Tokens. | `your_jwt_secret_here` |
| `JWT_EXPIRES_IN` | Token expiration timeframe. | `7d` |
| `TWITCH_ID` | Twitch API public client ID. | `your_twitch_client_id_here` |
| `TWITCH_SECRET` | Twitch API private client secret. | `your_twitch_client_secret_here` |
| `FFMPEG_PATH` | Path to an SRT-enabled FFmpeg binary (`ffmpeg` on Linux; `/opt/homebrew/opt/ffmpeg-full/bin/ffmpeg` on macOS). | `ffmpeg` |
| `MAX_TRACKS` | Maximum number of tracks allowed per stream. | `16` |
| `LOG_LEVEL` | Detail of the backend logs: `error`, `warn`, `info` or `debug`. See [Logs](../resilience/logging.md). | `info` |
| `DEMO_USER_NAME` | Username for the automated demo publisher account. | `"FOVDemo"` |
| `DEMO_USER_EMAIL` | Email address for the automated demo publisher account. | `"fovdemo@integration.local"` |
| `DEMO_USER_PASSWORD` | Password for the automated demo publisher account. | `a_secure_password_here` |

### Docker Volumes & Storage

| Volume / Mount | Target Container | Purpose |
| --- | --- | --- |
| `./backend/media:/var/media:z` | `backend` | Stores persistent media assets and generated HLS video segments. |
| `fov-db:/var/lib/postgresql` | `fov-db` | Named volume ensuring database records persist across restarts. |
| `./fovwebdb.sql:/docker-entrypoint-initdb.d/init.sql:z` | `fov-db` | Seeds the schema and initial data on first-time initialization. |
| `./nginx.conf.template:/etc/nginx/templates/default.conf.template:ro,z` | `nginx` | Provides the Nginx reverse proxy configuration template for routing traffic. |

### Docker Networking

| Network Name | Type | Purpose |
| --- | --- | --- |
| `frontend` | Bridge | Connects `backend`, `frontend`, and `nginx` for HTTP/API/Socket.IO/SPA traffic. |
| `backend` | Internal Bridge | Isolates `fov-db` and connects `backend` and `demo` internally. |
| `nginx-proxy-network` | External Bridge | Optional external network used to route traffic through an external reverse proxy. |

### Internal Container Variables (Hardcoded or Mapped in Compose)

For users modifying the architecture, these are the internal variables configured within `docker-compose.yml`:

| Variable | Target | Default / Configured Value | Description |
| --- | --- | --- | --- |
| `PORT` | `backend` | `4000` | Internal port that the backend listens on. |
| `DB_HOST` | `backend` | `fov-db` | Internal hostname to reach the database. |
| `DB_PORT` | `backend` | `5432` | Port number for database communication. |
| `DB_USER` | `backend` | `root` | Database user profile name. |
| `DB_NAME` | `backend` | `fovwebdb` | Target database name. |
| `SRT_PORT` | `backend` | `9999` | Base port for SRT stream ingest. |
| `FFMPEG_PATH` | `backend` | `/usr/bin/ffmpeg` | Path to FFmpeg inside the `backend` container. |
| `MEDIA_ROOT` | `backend` | `/var/media` | Directory mapped for persistent media and HLS storage. |
| `MAX_TRACKS` | `backend` | `16` | Maximum number of tracks allowed per stream. |
| `LOG_LEVEL` | `backend` | `info` | Detail of the backend logs. |
| `POSTGRES_DB` | `fov-db` | `fovwebdb` | Database created on PostgreSQL initialization. |
| `POSTGRES_USER` | `fov-db` | `root` | Administrative user created for PostgreSQL. |
| `API_URL` | `demo` | `http://backend:4000` | Internal backend URL used by the demo publisher. |
| `SRT_URL` | `demo` | `srt://backend:9999?mode=caller&latency=4000000&rcvbuf=134217728&sndbuf=134217728&peerlatency=4000000&tlpktdrop=0&nakreport=1` | SRT ingest target URL with buffer and latency parameters used by the `demo` publisher. |
| `DEMO_USER_NAME` | `demo` | `${DEMO_USER_NAME}` | Demo account username passed into the `demo` container. |
| `DEMO_USER_EMAIL` | `demo` | `${DEMO_USER_EMAIL}` | Demo account email passed into the `demo` container. |
| `DEMO_USER_PASSWORD` | `demo` | `${DEMO_USER_PASSWORD}` | Demo account password passed into the `demo` container. |
