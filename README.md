# Alloy workspace

This repository includes a minimal Docker-based frontend environment for Alloy sessions.

## Run locally

```sh
docker compose -f docker-compose.alloy.yaml up -d
```

The frontend listens on port `3000`. Alloy proxies it at `http://localhost:8080`.
