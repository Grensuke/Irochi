# Vibhinetra

**Passive network threat detection and incident review** · Irochi repository

Vibhinetra turns one-way network telemetry into alerts that an analyst can investigate. Six detectors examine traffic patterns, the incident engine groups related alerts, and a React dashboard streams updates as they arrive.

[Run the demo](#run-the-demo) · [Backend](backend/README.md) · [Frontend](frontend/README.md) · [Evaluation](docs/EVALUATION.md) · [Screenshot gallery](website_screenshots/)

![Vibhinetra interface from the project gallery](website_screenshots/Screenshot%202026-09-22%20210813.png)

## Run the demo

Install Docker with Compose. The local demo uses a synthetic traffic generator so you can follow an event through the system without capturing network traffic.

```bash
git clone https://github.com/Grensuke/Irochi.git
cd Irochi
cp .env.example .env
```

Set `DEMO_MODE=true` in `.env`, review the database and service settings, then start the stack.

```bash
docker compose up --build
```

1. Check [API health](http://localhost:8000/api/v1/health) and [interactive API documentation](http://localhost:8000/docs).
2. Open the [dashboard](http://localhost:5173). Select an alert to inspect its detector, time and supporting evidence.
3. Open the incident queue to see which events the system grouped together. Closing an incident changes its review status. Traffic continues to flow.

If the feed stays empty, inspect `docker compose logs traffic-generator backend` and check [the generator](backend/scripts/live_demo.py). Use `docker compose down` to stop the stack.

## What the demo shows

| Area | Current behaviour |
| --- | --- |
| Event processing | The demo synthesizes telemetry. The backend runs its feature, detection, storage and correlation pipeline on those events. |
| Dashboard | Alerts, summary data and telemetry use API or WebSocket connections. The analytics trend charts use sample data. |
| Access controls | Settings and role controls include mock interfaces. Keep the demo in an isolated development environment. |
| Model files | The repository includes the [DNS model directory](models/). The exfiltration model is a separate artifact. Check available model files before comparing results. |

## How an alert reaches the dashboard

```mermaid
flowchart TD
    A[Demo generator] --> C[Redpanda]
    B[Normalized traffic events] --> C
    C --> D[Windowed features]
    D --> E[Detector router]
    E --> F[Alert engine]
    F --> G[(PostgreSQL)]
    G --> H[Incident correlation]
    H --> I[Redis Pub/Sub]
    I --> J[FastAPI WebSocket]
    J --> K[React dashboard]
```

[Pipeline implementation](backend/app/services/pipeline.py) · [Architecture decisions](docs/architecture/SIH26145_CANONICAL_ARCHITECTURE_CHECKPOINT_FINAL.md) · [Event schema](docs/data/CANONICAL_EVENT_SCHEMA_FINAL.md)

## Detector coverage

The six modules share a pipeline. Their outputs describe observable traffic patterns. Vibhinetra operates passively, without probing hosts, decrypting payloads or blocking connections.

| Module | Signals under review |
| --- | --- |
| DDoS | Traffic volume and protocol anomalies |
| Reconnaissance | Port scanning patterns |
| DNS | Generated domains and possible tunnelling |
| TLS / C2 | Beaconing and unusual encrypted session behaviour |
| Exfiltration | Unusual outbound transfers |
| Anomaly | Deviations from a learned baseline |

### Interpreting the evidence

The [evaluation notes](docs/EVALUATION.md) distinguish synthetic detector checks from offline CIC-IDS2017 analysis. Reconstructed windows can make traffic appear burstier than it was. Noisy legitimate traffic can also trigger alerts. Review the underlying evidence before classifying an incident.

## API reference

The [FastAPI app](backend/app/main.py) mounts these routes under `/api/v1`.

| Method | Relative path | Purpose |
| --- | --- | --- |
| GET | `/health` | Check availability |
| GET | `/dashboard/summary` | Read dashboard totals |
| GET | `/alerts` and `/alerts/{alert_id}` | Browse and inspect alerts |
| GET | `/incidents` and `/incidents/{incident_id}` | Browse and inspect incidents |
| POST | `/incidents/{incident_id}/close` | Close an investigation |
| POST | `/narrative/generate` | Request an alert summary |
| WS | `/ws/alerts` and `/ws/telemetry` | Stream events |

## Deployment notes

The [development stack](docker-compose.yml) exposes Redpanda at `localhost:19092` for host tools. Containers use `redpanda:9092`. The [production Compose file](docker-compose.prod.yml) uses a separate build and reverse proxy. Set `DEMO_MODE=false` to disable synthetic traffic. Configure secrets, database credentials, allowed origins and model artifacts before deployment. Review authentication and access controls before exposing any service.

## Contributing

Read the [project guidelines](AGENTS.md) and [API contract draft](docs/shared/API_CONTRACT_DRAFT_v1.md) before changing shared behaviour. The [backend guide](backend/README.md) explains tests and evaluation. The [frontend guide](frontend/README.md) covers the development proxy and dashboard data sources.
