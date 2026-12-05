# Cloudflared Tunnel Fallback

## Temporary `cloudflared` HTTP/2 fallback

Use this workaround when upstream packet loss or UDP/QUIC throttling causes `cloudflared` tunnel dial timeouts and HTTP 502 errors while TCP remains viable. Leave `/etc/cloudflared/config.yml` unchanged.

Create a systemd drop-in and restart the service:

```bash
sudo mkdir -p /etc/systemd/system/cloudflared.service.d
printf '[Service]\nEnvironment="TUNNEL_TRANSPORT_PROTOCOL=http2"\n' | sudo tee /etc/systemd/system/cloudflared.service.d/protocol.conf
sudo systemctl daemon-reload
sudo systemctl restart cloudflared
```

Verify the environment override and registered connections:

```bash
systemctl show -p Environment cloudflared
sudo journalctl -u cloudflared -n 20 --no-pager
```

The first command should show `Environment=TUNNEL_TRANSPORT_PROTOCOL=http2`; the journal should show connections registered with `protocol=http2`.

After the upstream issue is resolved, remove the override and restart:

```bash
sudo rm -f /etc/systemd/system/cloudflared.service.d/protocol.conf
sudo rmdir --ignore-fail-on-non-empty /etc/systemd/system/cloudflared.service.d
sudo systemctl daemon-reload
sudo systemctl restart cloudflared
```

Verify that the override is cleared and QUIC is active again:

```bash
systemctl show -p Environment cloudflared
sudo journalctl -u cloudflared -n 20 --no-pager
```

The first command should return `Environment=`; the journal should show connections registered with `protocol=quic`.
