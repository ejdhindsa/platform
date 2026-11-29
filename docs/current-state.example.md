# Current Server State (Template)

Copy this file to `docs/current-state.md` and fill it in before writing Ansible roles for an existing server.

`docs/current-state.md` is gitignored on purpose. Keep all real host details, usernames, ports, domains, routes, and service layouts in that local copy only. Never put raw secrets, private keys, tokens, or password hashes in either file.

Keep the local file updated whenever you discover something new on the host before adopting it. Once a component is managed by Ansible, the playbook becomes the source of truth and this doc stays as a baseline reference.

---

## Host & OS

> Baseline machine info. Captures the OS, hardware limits, clock/swap setup, and scheduled background jobs so you know what the server is running before touching anything.

- OS / Kernel: `<distro and version>`, `<kernel>`
- Specs: `<vCPUs>`, `<RAM>`, `<disk>`
- Hostname / Timezone: `<hostname>`, `<timezone>`
- Swap: `<path and size, plus whether it is in /etc/fstab>`
- Cron / Timers: `<list any user/root cron jobs and non-default systemd timers>`

---

## Users, SSH & Security

> Access control and host hardening. Documents who can log in, how sudo works, what ports are exposed, and what is currently protecting the machine so Ansible does not lock you out.

- Users & sudo:
  - `<admin-user>`: groups (`<groups>`), sudo rule (`<where it is defined>`)
  - `<deploy-user>`: groups (`<groups>`), restricted key (`<forced command if any>`)
- SSH (`sshd_config` / `sshd_config.d/`):
  - Port: `<port>`
  - Root login / password auth / pubkey auth / forwarding settings: `<values>`
- Firewall (UFW or similar):
  - Default policies (incoming / outgoing / routed)
  - Allowed inbound rules
- Intrusion prevention & auto-updates:
  - `fail2ban` jails and watched ports (if installed)
  - `unattended-upgrades` config
- Listening sockets (`ss -tlnp`):
  - `<address:port>` — `<process>` (`<brief note>`)

---

## Container Runtime

> Container engine setup and shared state. Records how Docker is installed, whether log rotation is configured, and which networks or volumes existing containers depend on.

- Docker / Compose version: `<versions>`
- Apt repo / install method: `<source>`
- `/etc/docker/daemon.json`: `<present/missing, logging driver and limits>`
- Networks: `<list shared/external networks and subnets>`
- Volumes: `<list named volumes that hold persistent state>`

---

## Managed Services

> Services you plan to bring under Ansible. Repeat this block for each service so you know its file locations, runtime config, expected env var names (never values), and any scripts or proxy routes tied to it.

### `<service-name>`

- Location: `<path to compose file or config>`
- Runtime: `<container image or systemd unit, restart policy, exposed/bound ports, networks>`
- Volumes / mounts: `<list bind mounts and named volumes>`
- `.env` keys (names only): `<KEY_ONE, KEY_TWO, ...>`
- Scripts / routing: `<any deploy scripts, reverse proxy routes, or auth middleware>`

---

## Unmanaged Services

> Boundary notes for anything staying outside Ansible for now. Call out shared networks, proxy configs, or host mounts so new roles do not accidentally break unmanaged workloads.

- `<notes on shared networks, proxy files, or host resources that Ansible must leave intact>`

---

## Issues to Fix During Adoption

> Running list of rough edges found during discovery (missing log rotation, loose permissions, fragile mounts, etc.) that you intend to clean up once the host is managed as code.

- `<issue 1 and planned fix>`
- `<issue 2 and planned fix>`
