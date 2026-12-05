# Network Diagnostics and Tunnel Fallback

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
journalctl -u cloudflared -n 20
```

The first command should show `Environment=TUNNEL_TRANSPORT_PROTOCOL=http2`; the journal should show connections registered with `protocol=http2`.

After the upstream issue is resolved, remove the override and restart:

```bash
sudo rm -f /etc/systemd/system/cloudflared.service.d/protocol.conf
sudo rmdir --ignore-fail-on-non-empty /etc/systemd/system/cloudflared.service.d
sudo systemctl daemon-reload
sudo systemctl restart cloudflared
```

Verify with `journalctl -u cloudflared -n 20` that connections register with `protocol=quic`.

## Netcup Rescue System network verification

### Enter the Rescue System

Shut down the guest cleanly before enabling **SCP -> Media -> Rescue system** in the Netcup control panel. This avoids an ungraceful reset that could damage databases or containers:

```bash
sudo shutdown -h now
```

The Rescue System runs entirely in RAM. Save diagnostic output to files and copy every file to a local machine with `scp` before running `poweroff`; files left only in the rescue environment will be lost.

Create a directory for rescue-side captures:

```bash
mkdir -p /tmp/netcup-network-diagnostics
```

### Check network configuration

Netcup's Debian testing rescue image may not include `isc-dhcp-client` (`dhclient`). If available, use `dhcpcd` in test mode instead:

```bash
command -v dhcpcd
dhcpcd -4 -T -t 15 eth0
```

On statically provisioned VPS instances, this test may fall back to an IPv4 link-local (`169.254.x.x`) address. That does not by itself indicate a fault: static IPv4 connectivity may still work normally. Check the configured interface and route, and test the gateway if needed:

```bash
ip -4 addr show dev eth0
ip -4 route
ping -4 -c 5 <GATEWAY_IPV4>
```

### Capture evidence for a vendor escalation

Run the outbound 500-ping MTRs from the Rescue System:

```bash
mtr -4 -rwzc 500 1.1.1.1 | tee /tmp/netcup-network-diagnostics/mtr-outbound-public.txt
mtr -4 -rwzc 500 <CLIENT_IP> | tee /tmp/netcup-network-diagnostics/mtr-outbound-client.txt
```

Run the inbound 500-ping MTR from an external client:

```bash
sudo mtr -4 -rwzc 500 <VPS_IPV4> | tee mtr-inbound-vps.txt
```

Measure TCP throughput in both directions from the Rescue System. The TCP output includes retransmission counts; retain it with the throughput results:

```bash
iperf3 -4 -c fra.speedtest.clouvider.net -p 5201 -t 20 | tee /tmp/netcup-network-diagnostics/iperf3-upload.txt
iperf3 -4 -c fra.speedtest.clouvider.net -p 5201 -t 20 -R | tee /tmp/netcup-network-diagnostics/iperf3-download.txt
```

Include the timestamp, VPS address (`<VPS_IPV4>`), rescue environment details, and all MTR and `iperf3` output in the vendor escalation. Copy the rescue-side files to a local machine before shutting down the Rescue System:

```bash
scp -r <RESCUE_USER>@<VPS_IPV4>:/tmp/netcup-network-diagnostics <LOCAL_DESTINATION>
```

When all output is safely copied, shut down the Rescue System:

```bash
poweroff
```
