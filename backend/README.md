# Vibhinetra backend

The FastAPI service consumes Redpanda events, computes time-window features, runs detectors and stores alerts in PostgreSQL. Redis Pub/Sub delivers updates to WebSocket clients.

[Demo setup](../README.md#run-the-demo) · [API reference](../README.md#api-reference) · [Configuration](app/core/config.py) · [Evaluation methods](../docs/EVALUATION.md)

## Trace an event

1. The [pipeline](app/services/pipeline.py) consumes a message and builds a feature record.
2. The [router](app/services/detectors/router.py) selects detectors and collects results.
3. The [alert engine](app/services/alert_engine.py) processes detector output. The [incident engine](app/services/incident_engine.py) groups related activity.
4. The [alert socket](app/api/websocket/alerts.py) and [telemetry socket](app/api/websocket/telemetry.py) serve dashboard subscribers.

## Development

For the full stack, use the [root Compose instructions](../README.md#run-the-demo). For host development, start PostgreSQL, Redis and Redpanda from the root with `docker compose up -d postgres redis redpanda`. Set the backend environment to use host addresses and published ports. The Redpanda host address is `localhost:19092`.

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
# Windows PowerShell alternative
# .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-test.txt
python -m uvicorn app.main:app --reload --port 8000
```

[requirements-test.txt](requirements-test.txt) includes the application dependencies. For runtime dependencies alone use [requirements.txt](requirements.txt).

## Tests and evaluation

Run these commands from `backend/` in the activated environment.

```bash
python -m pytest tests/test_pipeline.py -v
python -m pytest tests/ -v
```

The [pipeline tests](tests/test_pipeline.py) use mocked dependencies. To evaluate against external CIC-IDS2017 CSV files, supply the dataset directory to the [offline evaluator](tools/evaluate_detectors.py).

```bash
python tools/evaluate_detectors.py --dataset-dir /path/to/TrafficLabelling
```

Check `--help` for file overrides. Record the dataset, detector settings and model versions with the results. See [evaluation limitations](../docs/EVALUATION.md) before comparing offline results with a live stream.
