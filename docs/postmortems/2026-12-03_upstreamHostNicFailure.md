# 2026-12-03: Upstream Host NIC Failure & Intermittent Dual-Stack Packet Loss

- **Date:** 2026-12-03
- **Authors:** @ejdhindsa
- **Status:** Complete
- **Severity:** P2

---

## Summary

From December 3 to December 4, 2026, the primary production VPS experienced persistent, intermittent 2–10 second total network blackouts (~5–6% bidirectional packet loss), triggering synchronized HTTP 502 Bad Gateway errors across public services and resetting active SSH sessions. After isolating and fixing a separate IPv6 gateway typo in the vendor's default Netplan image and mitigating user-facing impact by switching `cloudflared` from QUIC to HTTP/2, bidirectional 500-ping `mtr` and `iperf3` tests inside the provider's RAM-based Rescue System proved the fault sat below the guest OS. Provider infrastructure engineering replaced the physical host node's faulty NIC on December 4, restoring 0.0% packet loss across IPv4 and IPv6.

## Impact

- **Services affected:** `caddy`, `glance`, `beszel`, `tinyauth`, `memos`, `pocket-id`, `bentopdf`, `it-tools`, `uptime-kuma`, `drive-downloader`, `backrest`, `shortener_app`, six other private services, and direct SSH access.
- **Downtime duration:** ~36 hours of intermittent degradation (2–10s blackouts occurring multiple times per minute before mitigation); ~20 minutes of planned maintenance downtime for Rescue System verification; ~15 minutes of unplanned hard downtime during physical host NIC replacement.
- **User impact:** Intermittent HTTP 502 Bad Gateway responses across `*.ekamjot.me` subdomains, frequent Socket.IO disconnections in applications, and dropped SSH sessions.
- **Data exposure:** None.

## Timeline

All times in UTC.

- **2026-12-03 03:54** - Incident begins; Uptime Kuma fires synchronized HTTP 502 alerts across `music`, `watch`, `books`, and `home` endpoints. Custom dual-stack ICMP monitor (`netwatch`) confirms simultaneous IPv4 and IPv6 blackouts.
- **2026-12-03 04:05** - Operator begins investigation; guest OS checks clear Docker containers (`0` restarts), memory (~15% used), CPU steal (`< 0.01%`), `nf_conntrack`, and `eth0` interface error counters.
- **2026-12-03 04:08** - Secondary defect identified and resolved: provider's default `/etc/netplan/50-cloud-init.yaml` contained a malformed IPv6 gateway (`fe:80::1`), causing multipath routing and 30% IPv6 packet loss. Corrected to `fe80::1` and locked cloud-init network config; simultaneous dual-stack drops persisted.
- **2026-12-03 04:11** - Graceful guest shutdown and cold power cycle executed via control panel; 20 dual-stack outages logged within 16 minutes of boot (including a 10-second continuous blackout from `04:17:41` to `04:17:51`) with zero VM clock stalls.
- **2026-12-03 04:21** - Bidirectional `mtr` and `iperf3` captures confirm 6.7% outbound loss at first-hop gateway (`<GATEWAY_IPV4>`), 15.0% inbound loss at the VPS hop, and a 3-second `0.00 bits/sec` download stall (`2,292` retransmissions).
- **2026-12-03 04:35** - Mitigation deployed: `cloudflared` transport protocol switched from QUIC to HTTP/2 via systemd drop-in override (`/etc/systemd/system/cloudflared.service.d/protocol.conf`), stabilizing tunnel connections across brief packet drops.
- **2026-12-03 04:45** - Support ticket filed with provider including bidirectional `mtr`, `iperf3`, and `netwatch` logs.
- **2026-12-03 15:17** - Per Tier 1 support request, VPS booted into provider's Debian testing RAM Rescue System (`Linux 7.1.12+deb14-amd64`), bypassing guest Ubuntu OS completely.
- **2026-12-03 15:38** - Rescue System 500-ping `mtr` and `iperf3` tests complete, reproducing 5.4%–6.0% outbound loss at hop 1, 5.0% inbound loss at the VPS hop, and 4,112 upload retransmissions; results submitted to support and ticket escalated to Level 2 infrastructure engineering.
- **2026-12-04 10:00** - Provider triggers host node maintenance window, replaces the physical host system's NIC, and restarts the node.
- **2026-12-04 17:05** - Provider engineering confirms physical host NIC replacement on ticket.
- **2026-12-04 23:39** - Post-replacement 500-ping dual-stack `mtr` traces confirm 0.0% packet loss on IPv4 and IPv6; `iperf3` sustains 2.72 Gbits/sec with zero stalls.
- **2026-12-05 00:10** - Temporary `cloudflared` HTTP/2 override and diagnostic scripts removed; `cloudflared` verified running over primary `quic` protocol across all four edge tunnels. Incident resolved.

## Root cause

The primary root cause was a failing physical network interface card (NIC) on the provider's underlying hypervisor host node. Because frames were being dropped at the physical host NIC / switch boundary below the KVM `virtio_net` interface, the guest kernel experienced zero CPU steal, clock drift, or interface driver errors while experiencing 2–10 second blackouts across both IPv4 and IPv6 simultaneously.

A secondary contributing factor was a syntax typo (`via: "fe:80::1"` instead of `via: "fe80::1"`) in the provider's default `/etc/netplan/50-cloud-init.yaml` template, which degraded IPv6 routing and exacerbated `cloudflared` QUIC connection timeouts until corrected.

## What went well

- **Rapid downstream detection:** Uptime Kuma detected the synchronized HTTP 502 failures across all public endpoints within minutes of onset.
- **Systematic layer-by-layer isolation:** Auditing container health, `nf_conntrack`, CPU steal, and `eth0` counters cleanly ruled out application-layer bottlenecks before escalating to the hosting provider.
- **Effective blast-radius mitigation:** Overriding `cloudflared` to use HTTP/2 over TCP via a systemd drop-in eliminated tunnel dial timeouts and stopped user-facing 502 alerts while awaiting physical hardware replacement.
- **Irrefutable vendor escalation:** Capturing 500-ping bidirectional `mtr` traces and `iperf3` throughput stalls inside the provider's own Rescue System bypassed Tier 1 pushback and led directly to Level 2 NIC replacement.

## What went badly

- **Vendor Netplan template defect:** The default cloud-init network configuration shipped with an invalid IPv6 gateway (`fe:80::1`), creating an initial confounding failure mode that had to be fixed before proving the underlying hardware fault.
- **Missing first-hop packet-loss telemetry:** The observability stack lacked direct ICMP/packet-loss probes against the first-hop gateway, requiring ad-hoc shell scripts (`netwatch`) to quantify blackout duration and frequency during the incident.
- **Planned downtime for rescue verification:** Reproducing the fault inside the ephemeral RAM Rescue System required taking all 18 production containers offline for ~20 minutes despite existing guest-level `mtr` and `iperf3` evidence.

## Action items

Concrete preventative actions tracked as GitHub issues:

| Action Item                                                                                                                        | Type     | Owner      | GitHub Issue / Status |
| :--------------------------------------------------------------------------------------------------------------------------------- | :------- | :--------- | :-------------------- |
| Codify Netplan IPv6 gateway validation (`fe80::1`) and `99-disable-network-config.cfg` into Ansible host baseline role             | Prevent  | @ejdhindsa | #7                    |
| Deploy Prometheus `blackbox_exporter` ICMP probes targeting first-hop IPv4/IPv6 gateways and `1.1.1.1` to alert on >1% packet loss | Detect   | @ejdhindsa | #8                    |
| Document `cloudflared` HTTP/2 transport fallback override and Rescue System diagnostic workflow in the platform runbooks           | Mitigate | @ejdhindsa | #9                    |
