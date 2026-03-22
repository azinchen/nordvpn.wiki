# Automatic Reconnection

The container supports three reconnection mechanisms: scheduled switching, connection failure handling, and health monitoring.

## Scheduled Reconnection

Use `RECREATE_VPN_CRON` to periodically switch to a different server. This uses standard cron syntax.

```bash
# Reconnect every 6 hours at minute 0
-e RECREATE_VPN_CRON="0 */6 * * *"

# Reconnect daily at 3 AM
-e RECREATE_VPN_CRON="0 3 * * *"

# Reconnect every 4 hours
-e RECREATE_VPN_CRON="0 */4 * * *"
```

When triggered, the cron job stops the `svc-nordvpn` service, which causes it to restart automatically. On restart, `vpn-config` re-fetches the server list and selects a new server based on current load.

## Connection Failure Handling

Use `OPENVPN_OPTS` to control OpenVPN's behavior when the connection drops:

```bash
# Force reconnect to different server on connection loss
-e OPENVPN_OPTS="--pull-filter ignore ping-restart --ping-exit 180"

# Alternative: More aggressive reconnection
-e OPENVPN_OPTS="--ping 10 --ping-exit 60 --ping-restart 300"
```

| Option | Effect |
|--------|--------|
| `--ping-exit N` | Exit OpenVPN if no ping response in N seconds (triggers service restart → new server) |
| `--ping-restart N` | Restart connection after N seconds of no pings (stays on same server) |
| `--pull-filter ignore ping-restart` | Ignore server-pushed ping-restart, use your own value |
| `--ping N` | Send ping every N seconds |

Using `--ping-exit` causes OpenVPN to **exit** on timeout, which triggers svc-nordvpn to restart and pick a new server. Using `--ping-restart` keeps the same server.

## Connection Health Monitoring

Use the `CHECK_CONNECTION_*` variables for active health probing:

```bash
-e CHECK_CONNECTION_CRON="*/5 * * * *"
-e CHECK_CONNECTION_URL="https://1.1.1.1;https://8.8.8.8"
-e CHECK_CONNECTION_ATTEMPTS=3
-e CHECK_CONNECTION_ATTEMPT_INTERVAL=10
```

| Variable | Default | Description |
|----------|---------|-------------|
| `CHECK_CONNECTION_CRON` | Disabled | Cron schedule for health checks |
| `CHECK_CONNECTION_URL` | `https://www.google.com` | URLs to probe (semicolon-separated) |
| `CHECK_CONNECTION_ATTEMPTS` | `5` | Number of retry attempts |
| `CHECK_CONNECTION_ATTEMPT_INTERVAL` | `10` | Seconds between retries |

### How it works

1. The `vpn-healthcheck` script sends HTTP HEAD requests to each configured URL
2. If any URL responds with 2xx/3xx, the check passes
3. If all URLs fail after all attempts, `vpn-reconnect` is triggered
4. `vpn-reconnect` stops and restarts the `svc-nordvpn` service, selecting a new server

## Recommended Setup

For most users, combining scheduled reconnection with health monitoring provides robust connectivity:

```yaml
environment:
  - RECREATE_VPN_CRON=0 */6 * * *           # Switch server every 6 hours
  - CHECK_CONNECTION_CRON=*/5 * * * *       # Check every 5 minutes
  - CHECK_CONNECTION_URL=https://1.1.1.1    # Fast, reliable endpoint
  - CHECK_CONNECTION_ATTEMPTS=3
  - OPENVPN_OPTS=--ping-exit 180            # Exit if server unresponsive for 3 min
```
