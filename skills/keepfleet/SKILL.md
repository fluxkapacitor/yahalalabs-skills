---
name: keepfleet
description: Manage and inspect devices in keepfleet (headless device manager for Raspberry Pis, Macs, Linux hosts, kiosks, NAS boxes, and LAN gear) via its remote MCP server or REST API.
---

# keepfleet Agent Skill

**keepfleet** (`https://keepfleet.app`) is a zero-dependency headless device manager combining Day-0 monitor-free hardware setup with Day-1+ fleet telemetry, Live Screen Peek, browser shell, agentless LAN monitoring, and plain-English diagnostics.

- Always spell **`keepfleet`** in lowercase.
- **Remote MCP Server (Streamable HTTP JSON-RPC 2.0):** `https://keepfleet.app/mcp`
- **Official MCP Registry:** `app.keepfleet/keepfleet`
- **Onboarding Prompt:** `https://keepfleet.app/agent-setup/prompt.md`
- **Workspace API Token:** Stored privately at `~/.keepfleet/api-token` (`chmod 600`, prefix `kf_pat_`).

---

## Authentication

Pass a keepfleet workspace API token (`kf_pat_*`) as a Bearer header on MCP or REST requests:

```sh
KEEPFLEET_URL="${KEEPFLEET_URL:-https://keepfleet.app}"
AUTH_HEADER="Authorization: Bearer $(cat "$HOME/.keepfleet/api-token")"
```

- To obtain a token interactively, run the Device-Code login flow from `https://keepfleet.app/agent-setup/prompt.md` (`POST /api/auth/device-code` → user approves at `verification_url` → `POST /api/auth/device-token`), or create one in **Dashboard → Account → AI Agent & API Tokens**.
- Never print, echo, or commit `~/.keepfleet/api-token`, `kf_pat_*`, `kf_enr_*`, `kf_dev_*`, or session cookies.

### Sample `mcp.json` (Claude Code, Cursor, Windsurf, Antigravity)

```json
{
  "mcpServers": {
    "keepfleet": {
      "url": "https://keepfleet.app/mcp",
      "headers": {
        "Authorization": "Bearer kf_pat_YOUR_TOKEN"
      }
    }
  }
}
```

---

## Available MCP Tools (`POST https://keepfleet.app/mcp`, 10 tools)

- `keepfleet_get_workspace` — Authenticated user, active workspace, role, plan tier, and device quota.
- `keepfleet_get_status` — Fleet summary counts (`managed`, `online`, `attention`, `offline`, `favorites`, `agent_count`, `agentless_count`).
- `keepfleet_list_devices` — List managed devices with optional `site_id`, `mode` (`agent`/`agentless`), `status` (`online`/`attention`/`offline`), or `favorite` filters.
- `keepfleet_get_device` — Single device telemetry (CPU, RAM, disk, temperature, uptime), watchdog rules, and plain-English health summary.
- `keepfleet_list_sites` — List configured physical sites in the workspace.
- `keepfleet_get_audit_log` — Read recent workspace operational audit events.
- `keepfleet_update_device` — Update device metadata (`name`, `site_id`, `device_type`, `is_favorite`, `is_site_relay`, `admin_url`, `kiosk_url`, `notes`).
- `keepfleet_ping_device` — Run an on-demand ICMP/TCP latency check on an agentless LAN device via an online Network Relay.
- `keepfleet_peek_screen` — Capture a Live Screen Peek snapshot from an online agent device.
- `keepfleet_device_action` — Run `exec` (with `cmd`), `reload` (optional `url`), `update_agent`, `reboot`, `wol` (Wake-on-LAN), or `clear_peek`.

---

## Core REST Endpoints

### Fleet Status & Inventory
- `GET /api/public-info` — Public brand, version, server URL, and onboarding prompt URL.
- `GET /api/auth/me` — Current authenticated user, active workspace, plan limits, and device quota.
- `GET /api/status` — Fleet counts, `cloud_mode`, and `install_cmd`.
- `GET /api/devices` — List managed devices (`?site_id=home`, `?mode=agent|agentless`, `?status=online|attention|offline`, `?favorite=true`).
- `GET /api/devices/:id` — Single device details, telemetry, watchdog rules, and AI summary.
- `POST /api/devices` — Add or update a pinned agentless LAN device (`name`, `addr`, `mac`, `device_type`, `site_id`, `admin_url`).
- `PATCH /api/devices/:id` — Update device fields (`name`, `site_id`, `device_type`, `is_favorite`, `is_site_relay`, `admin_url`, `kiosk_url`, `notes`).

### Device Actions (`POST /api/devices/:id/action`)
- **Agent devices:** `{"action": "peek"}`, `{"action": "exec", "cmd": "uptime"}`, `{"action": "reload", "url": "..."}`, `{"action": "update_agent"}`, `{"action": "reboot"}`, `{"action": "clear_peek"}`.
- **Agentless devices:** `{"action": "ping"}`, `{"action": "fingerprint"}`, `{"action": "wol"}`.

### LAN Discovery, Telemetry & Provisioning
- `GET /api/discover` | `POST /api/discover/scan` | `POST /api/discover/fingerprint`
- `GET /api/devices/:id/metrics?range=1h|24h|7d|30d`
- `GET /api/sites` | `POST /api/sites` | `PATCH /api/sites/:id` | `DELETE /api/sites/:id`
- `GET /api/audit?limit=100`
- `POST /api/enroll-tokens` — Mint short-lived enrollment token for installing `keepfleet-agent.py` via `install.sh`.
- `POST /api/provision/bundle` | `POST /api/provision/overlay` — Generate `cloud-init`, OpenWRT, Tailscale, or WireGuard Day-0 configs.

---

## Safety Guardrails

- Always ask the user for explicit confirmation before running `reboot`, mutating shell commands (`exec`), `POST /api/devices/:id/uninstall`, `/uninstall.sh`, `DELETE /api/devices/:id`, `DELETE /api/sites/:id`, `DELETE /api/audit`, or installing the agent on a host.
- Never print or exfiltrate `kf_pat_*`, `kf_enr_*`, `kf_dev_*`, `gemini_api_key`, or `alert_webhook_url`.
