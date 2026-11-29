# 0003. Use Ansible Vault for Secrets Management

- Status: accepted
- Date: 2026-11-28

---

## Context

This repository is public, so no plaintext credentials, database URLs, API keys, or service tokens can be committed to Git. At the same time, Ansible needs to template `.env` files, proxy auth hashes, and service credentials onto the VPS during normal runs and full rebuilds.

As a solo operator learning the stack, we need a secrets workflow that works directly with Ansible, avoids leaking sensitive data into a public repo, and has a clear story for where the master key lives and what happens if it is lost.

---

## Options Considered

1. **Ansible Vault (gitignored encrypted files + committed `*.example` templates)**:
   - _Pros:_ Built directly into `ansible-core` with zero extra binaries or external SaaS dependencies, encrypts secrets with AES-256, and plugs straight into playbooks and templates. Keeping real encrypted vault files gitignored alongside public `vault.yml.example` templates avoids putting even ciphertext in a public repo.
   - _Cons:_ Requires managing a vault passphrase separately, encrypted files cannot be meaningfully diffed, and local vault files must be backed up outside Git.
2. **SOPS + `age`**:
   - _Pros:_ Encrypts only YAML values while keeping keys readable for clean Git diffs; uses modern key-based encryption and works outside Ansible (e.g., Terraform or standalone config files).
   - _Cons:_ Introduces additional CLI tools (`sops`, `age`) and extra Ansible plugins (`community.sops`) before we even have a need for multi-tool secret decryption.
3. **1Password CLI (`op`) / external secret manager lookup**:
   - _Pros:_ Centralizes secrets in a password manager with easy rotation and leaves no secret files on disk.
   - _Cons:_ Couples playbook runs to a third-party CLI, active authentication sessions, and network access, adding friction for local VM testing and rebuilds.
4. **Do nothing (manage secret files manually on the VPS)**:
   - _Pros:_ No encryption setup required.
   - _Cons:_ Prevents rebuilding the server end-to-end from code and risks losing credentials if the host fails.

---

## Decision

We will use Ansible Vault to manage secrets for host and application configuration. Only `vault.yml.example` templates listing expected variable names will be committed to Git; real encrypted `vault.yml` files stay gitignored and are backed up outside the public repository. The vault master passphrase lives exclusively in our password manager and is never committed to Git.

---

## Consequences

- **What gets easier:** Secrets integrate directly into Ansible roles and templates with no extra tooling beyond `ansible-core`, and the public repo stays free of both plaintext and encrypted secret material.
- **What gets harder:** Running playbooks requires providing the vault passphrase at runtime (via `--ask-vault-pass` or an untracked local password file). If the master passphrase is lost, existing encrypted `vault.yml` files are permanently unrecoverable—recovery means retrieving or rotating the underlying secrets from their upstream providers and password manager, then creating a new encrypted `vault.yml`.
- **When to revisit:** If Terraform or multi-tool workflows need Git-committed encrypted files with readable key diffs (where SOPS + `age` fits better), or if multiple operators need shared access and automated rotation.
