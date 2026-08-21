# AstrBot Production Deployment

This repository stores the deployment configuration for the AstrBot and NapCat
containers running on the new server.

## Deployment Path

The production files are stored at:

```text
/opt/dorianvale/astrbot
```

The stack runs:

- AstrBot on the internal Docker network
- nginx as the public WebUI entry point on port `6185`
- NapCat WebUI on port `6099`

## Files

- `compose.yml`: AstrBot, nginx, and NapCat service definitions
- `nginx.conf`: gzip, static asset caching, API proxy, and WebSocket proxy

## Deploy Or Update

```bash
cd /opt/dorianvale/astrbot
sudo docker compose config
sudo docker compose up -d --remove-orphans
```

AstrBot must pass its health check before nginx starts. This avoids temporary
`502 Bad Gateway` responses while AstrBot installs plugins during cold starts.

## Verification

```bash
sudo docker compose ps
curl -I http://127.0.0.1:6185/
curl -sS --compressed -D - -o /dev/null \
  -H "Accept-Encoding: gzip" \
  http://127.0.0.1:6185/assets/index-CcZifmo7.js
```

The main JavaScript response should include `Content-Encoding: gzip`. The
browser dashboard is available at:

```text
http://159.75.52.151:6185/
```

## Data

AstrBot state and NapCat login data are bind-mounted from:

- `./data`
- `./napcat-data`

These directories are intentionally ignored by Git because they can contain
credentials, tokens, chat history, and QQ login state.
