---
title: GitHub Actions SSH Host Fingerprint and Handshake Troubleshooting
tags: configs, server, ssh, host-key, fingerprint, github-actions, appleboy, drone-ssh, phisiobook
when: resolving ssh host key fingerprint mismatch or SSH handshake failures in Phisiobook GitHub deployment workflows
---

# GitHub SSH Host Fingerprint

## Two different SSH keys

- **Client deploy key:** Generate the private key on the laptop or a trusted key-generation workflow. Put the complete private key in GitHub Environment secret `SSH_KEY`; put its matching **public** key in the VPS deployment user's `~/.ssh/authorized_keys`.
- **Server host key:** Generated and held by the VPS SSH server, normally `/etc/ssh/ssh_host_ed25519_key` with public half `.pub`. The GitHub Environment variable `SSH_FINGERPRINT` must identify this **server host public key**, not the laptop's deploy key. Obtain it through a trusted VPS console or verify an independently trusted record before saving it in GitHub.

All three remote workflows (`deploy.yml`, `setup-dependencies.yml`, `setup-cloudflare-nginx.yml`) pass `SSH_FINGERPRINT` to `appleboy/ssh-action`. The action describes this input as the SHA256 fingerprint of the host public key. The `ssh: handshake failed: ssh: host key fingerprint mismatch` error happens before any remote deployment script starts.

## Obtain and compare

On the VPS through a trusted console:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub -E sha256
sudo sshd -T | grep -i '^hostkey '
```

Copy the `SHA256:...` value, without the key size, path, or algorithm suffix, to the selected GitHub Environment variable `SSH_FINGERPRINT`. Confirm the Environment chosen by the workflow and its `SSH_HOST`/`SSH_PORT`; a different IP, rebuilt VPS, or changed SSH host keys changes the expected fingerprint. If SSH offers a different host key algorithm than the one inspected, compare the fingerprint of the actual offered host key; do not assume Ed25519 is always selected.

From a laptop, `ssh-keyscan -p <port> <host>` can collect the server's public host key for comparison, but the network result alone is **not** proof that it is authentic. Verify it against the trusted console before updating the GitHub value. Do not disable fingerprint verification to silence a mismatch.

## Failure map

| Error | Likely boundary |
| --- | --- |
| `host key fingerprint mismatch` | `SSH_FINGERPRINT` does not match the server key presented by the specified `SSH_HOST` and port. |
| `unable to authenticate` / `permission denied (publickey)` | Wrong `SSH_KEY`, wrong `SSH_USER`, missing public key in that user's `authorized_keys`, or SSH permissions. |
| Connection refused/timed out | Wrong host/port, firewall, SSH service, or routing. |
| Nginx setup reports passwordless sudo needed | SSH succeeded, but the deploy account cannot run `sudo -n` for host Nginx setup. |

The Nginx workflow checks that `SSH_KEY` is an unencrypted private key, including its BEGIN/END lines, before connecting. The setup workflows may use GitHub Environment values; a correctly updated repository variable will not fix a different Environment value. Re-run the failed job only after comparing the trusted host key and target.

## Sources

- Local repository: `D:\learning\phisiobook-api\.github\workflows\deploy.yml`, `setup-dependencies.yml`, `setup-cloudflare-nginx.yml`, `README.md` (inspected 2026-11-23).
- [appleboy ssh-action input reference](https://github.com/appleboy/ssh-action/blob/master/README.md)
- [appleboy action fingerprint definition](https://github.com/appleboy/ssh-action/blob/master/action.yml)
