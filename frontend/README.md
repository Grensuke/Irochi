# Vibhinetra dashboard

The React, TypeScript and Vite client displays incident details, network telemetry and alert updates. [Start the demo](../README.md#run-the-demo) · [API routes](../README.md#api-reference)

## Data sources

| View | Data source |
| --- | --- |
| Alerts and dashboard summary | REST endpoints on the FastAPI backend |
| Live feed | Alert WebSocket |
| [Network](src/pages/Network.tsx) | [Telemetry hook](src/hooks/useLiveTelemetry.ts) using `/api/v1/ws/telemetry` |
| [Analytics](src/pages/Analytics.tsx) | Dashboard summary plus sample trend and distribution data |
| [Settings](src/pages/Settings.tsx) | Mock team and role controls with no persistent authorization changes |

A live connection can carry synthetic traffic when the demo generator is enabled.

## Running with Docker (Recommended)

The frontend is configured to run inside a Docker container orchestrated by the root `docker-compose.yml`. This automatically routes API requests to the backend container.

```bash
docker compose up --build
```
The application will be available at `http://localhost:5173`.

## Local Development Setup

If you are developing the frontend locally without Docker:

```bash
cd frontend
npm install
npm run dev
```

### Proxy Configuration
During local development, `vite.config.ts` proxies all API requests starting with `/api` to the backend. By default, it uses the `PROXY_TARGET` environment variable. Set `PROXY_TARGET` in the shell before starting Vite to override `localhost:8000`. Supply a host and port without a protocol. See [vite.config.ts](vite.config.ts).

## Build for Production

```bash
npm run build
```
Note: In a production environment, you will need a reverse proxy (like Nginx) to serve the static files and handle API/WebSocket routing to the backend, as the Vite dev server proxy is not used.
