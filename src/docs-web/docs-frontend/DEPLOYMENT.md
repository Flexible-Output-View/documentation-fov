# FOV Frontend - Deployment Guide

The frontend is a set of static files. With Docker, they are built and served for you: see the [Deployment Guide](../deploy_aio.md). This page explains how to build and serve them yourself.

## 1. Build

You need Node.js 22.

```bash
cd fov-angular
npm ci
sed 's|API_URL_HERE|/api|' src/environments/environment.example.ts > src/environments/environment.ts
npm run build
```

The website is in `dist/fov-angular/browser`.

`/api` means that the website and the API share the same address. This is the simplest choice: the security headers of our nginx configuration only allow calls to the same address.

## 2. Serve

Any web server works, with two rules:

- an unknown address must return `index.html`, because Angular handles the routes in the browser;
- `/api` and `/socket.io/` must go to the backend, with WebSocket enabled on `/socket.io/`.

With nginx, start from [`nginx.conf.template`](https://github.com/Flexible-Output-View/web-fov/blob/main/nginx.conf.template). It already contains the security headers and the two routes of the backend. Replace `http://backend:4000` with the address of your backend, and serve the files in `/`:

```nginx
location / {
    # keep the add_header lines of the template here
    root /srv/web-fov/fov-angular/dist/fov-angular/browser;
    try_files $uri $uri/ /index.html;
}
```

The backend is explained in [Without Docker](../docs-backend/DEPLOYMENT.md#without-docker).

## 3. Check

- The home page opens, and reloading `/discover` does not answer 404
- `https://your-domain/api/health` answers `{"ok":true,"db":"up",...}`
- Login and chat work
- A stream plays with all its tracks

## With Docker

`fov-angular/Dockerfile` does the same build, then serves the files on port `4200`. The image of each version is public:

```bash
docker pull ghcr.io/flexible-output-view/fov-frontend:main
```

It must run behind the nginx configuration above: alone, it does not know the backend.
