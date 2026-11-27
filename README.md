# back4app-us-xray

xray (VLESS + WebSocket) container for Back4App Containers, free tier
(0.25 shared CPU / 256 MB RAM / 100 GB transfer, USA region, no card).

Back4App terminates TLS at the edge; xray serves plain VLESS+WS on `$PORT`
(falls back to 10000; the port is read from `EXPOSE`).

## Environment variables (set in the Back4App dashboard, runtime only)

- `UUID` — VLESS client id (required)
- `WS_PATH` — WebSocket path
- `PORT` — injected by Back4App; do not set

No credentials are stored in this repo.

## Known free-tier limits

- The public URL is temporary: it expires 60 minutes after deployment
  (Back4App blog, Sep 2026). A redeploy brings the app back at a NEW URL,
  so this is a short-lived node, not a standing one.
- Autodeploy on push is paid; each new build is a manual dashboard action.
