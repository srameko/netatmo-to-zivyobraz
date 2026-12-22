# netatmo-to-zivyobraz

One Python script (`netatmo_to_zo.py`) in a container on a Raspberry Pi 5 (Docker Swarm, `linux/arm64`). Every `INTERVAL_SEC` it reads Netatmo (weather station, Home Coach) and OpenAQ (ČHMÚ air quality), pushes the values to the Živý obraz e-ink API and optionally draws on a BUSY Bar. `README.md` documents pushed keys, all environment variables, formulas and deployment.

## Commands

```bash
pip install -r requirements.txt pytest
pytest test_netatmo_to_zo.py -v
python netatmo_to_zo.py --once      # single cycle, needs real credentials
```

## Decisions

- No LLM calls (no clothing or ventilation advice, no summaries).
- Weather forecast text comes from a native Živý obraz widget, not from this container.
- Netatmo outdoor AQI is not used: it is a model (The Weather Company), not the sensor.

## Behaviour that must not regress

- Živý obraz push is one GET with all values per cycle. Never push null values. Stale or missing station/coach data is overwritten with `STALE_VALUE`, so the display never shows an old reading.
- Every HTTP call has a timeout and retries 5xx/429/network errors. BUSY Bar draws never retry. One failing source never blocks the others; a failed iteration is one ERROR line (traceback only at `LOG_LEVEL=DEBUG`).
- Alerts are sent on state change plus a reminder every `ALERT_REPEAT_HOURS`; state is in `/data/state.json`.
- The Netatmo refresh token is rotated and persisted on each run.
- The script is PID 1, handles SIGTERM and exits 0.

## Constraints

- Swarm: use `deploy:`, not `restart:`; no `init: true`; external network `home_network`; `mkdir -p` bind mounts before deploy.
- Secrets are Swarm secrets (`/run/secrets/<name>`) or environment variables, never in the repository.
- GitHub Actions are pinned to commit SHAs (Dependabot updates them); CI scans the image with Trivy.
