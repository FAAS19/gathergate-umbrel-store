# TensorForge Umbrel Community App Store

Official [Umbrel Community App Store](https://github.com/getumbrel/umbrel-community-app-store) for **[GatherGate](https://gathergate.app)**, a self-hosted magic-link client document intake portal, deterministic regional validator (AU/UK/US/EU checksums), per-record AES-256-GCM encrypted vault, and metadata-only MCP 2.0 server.

## Install on umbrelOS

1. Open your **Umbrel App Store**.
2. Click the menu icon (`...`) in the top-right corner and select **Community App Stores**.
3. Paste this repository URL and click **Add**:

   ```text
   https://github.com/FAAS19/gathergate-umbrel-store
   ```

4. Open **TensorForge App Store**, select **GatherGate**, and click **Install**.

## Configuration Notes

- **Client links (`BASE_URL`)**: On LAN, generated magic links default to `http://umbrel.local:3088`. Before sending links to external clients, expose GatherGate behind a TLS reverse proxy or tunnel and set `BASE_URL` to your public HTTPS origin.
- **Persistent storage**: SQLite WAL state and encrypted uploads are stored in `${APP_DATA_DIR}/data` (`/data` inside the container) and encrypted with `MASTER_KEY=${APP_SEED}`.
- **Auth isolation**: `app_proxy` whitelists client portal routes (`/c/*`, `/api/client/*`), public workspace assets (`/api/public/*`, `/assets/*`, `/favicon.svg`, `/site.webmanifest`), `/mcp` (Bearer-authenticated), and `/healthz`, while keeping operator routes behind Umbrel login and GatherGate authentication.

## Links

- Upstream repository: https://github.com/FAAS19/gathergate
- Documentation: https://gathergate.app/docs/deployment/one-click-templates/
- Support & issues: https://github.com/FAAS19/gathergate/issues
- Contact: `contact@tensorforge.dev`
