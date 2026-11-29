# 0002. Use Ansible for host configuration

- Status: accepted
- Date: 2026-11-28

---

## Context

We have an existing, hand-configured Linux VPS running live workloads that we need to bring under configuration-as-code before building an observability stack on top of it. Managing the server by hand over SSH leaves no reliable record of what changed, makes full rebuilds risky, and causes configuration drift over time.

As a solo operator running a single 8 GB VPS, we need a host configuration tool that can adopt an already-running brownfield server incrementally without disrupting active services, while keeping overhead low.

---

## Options Considered

1. **Ansible**:
   - *Pros:* Agentless over SSH (no persistent daemon consuming memory on the VPS), declarative modules that converge idempotently (`changed=0` on repeat runs), and `--check --diff` dry runs that make adopting a live brownfield host safe.
   - *Cons:* YAML playbooks can get verbose, execution over SSH is slower than local tools, and drift can still happen if manual edits are made between runs.
2. **Shell scripts (Bash / POSIX `sh`)**:
   - *Pros:* Zero extra dependencies, familiar syntax, fast to write initially.
   - *Cons:* Imperative by default. Re-running a script on an already-configured host can easily duplicate config lines, fail halfway through, or clobber state unless brittle guard checks are written for every step.
3. **`cloud-init`**:
   - *Pros:* Supported natively by most VPS providers and well suited for bootstrapping brand-new machines on first boot.
   - *Cons:* Built for one-time greenfield provisioning, not ongoing day-2 changes or adopting an existing brownfield server in place.
4. **Nix / NixOS**:
   - *Pros:* Atomic, reproducible system generations with built-in rollbacks and strong declarative guarantees.
   - *Cons:* Steep learning curve and requires replacing the current Linux distribution rather than adopting the live host incrementally.
5. **Do nothing (continue manual SSH administration)**:
   - *Pros:* Zero upfront effort.
   - *Cons:* Server state lives only in memory and shell history, turning disaster recovery or migration into guesswork.

---

## Decision

We will use Ansible (`ansible-core` and `ansible-lint` managed with `uv`) for all host-level configuration. The server will be broken down into focused roles and every change will be verified with `--check --diff` before applying it. Once a component is adopted, manual edits on the VPS are avoided in favor of playbook runs.

---

## Consequences

- **What gets easier:** Host configuration is version-controlled and idempotent—re-running the playbook converges cleanly (`changed=0`), surfaces manual drift in check mode, and allows rebuilding the full host setup on a throwaway VM.
- **What gets harder:** Even small tweaks require editing a role or variable file and running Ansible rather than making a quick change directly over SSH.
- **When to revisit:** If we move to immutable machine images (e.g., Packer + Terraform) or decide to rebuild on NixOS on a fresh host.
