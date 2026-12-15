# Ansible role: proxmox_exporter

Installs [pve-exporter](https://github.com/bigtcze/pve-exporter), a Prometheus
exporter for Proxmox VE, as a systemd service:
- the download is checked against the release checksums;
- the service runs as an unprivileged dynamic user;
- the API token secret is passed in as a systemd credential.

The exporter can run on a Proxmox host or anywhere that can reach the Proxmox
API.

## On a Proxmox host

By default the role also creates what the exporter needs on the Proxmox host
it runs on:

- the user `pve-exporter@pve`, which has no password;
- read-only rights (`PVEAuditor` on `/`);
- an API token, `pve-exporter@pve!exporter`.

The token secret is kept in `/etc/pve/priv/tokens/`, which only root can read.
In a cluster the account is created once and every node's exporter reads the
same secret.

```yaml
- hosts: proxmox
  become: true
  roles:
    - brcak_zmaj.almir_ansible.proxmox_exporter
```

This uses the `access` tasks of the `proxmox` role from the same collection.
Rename the account with `proxmox_exporter_token_user` and
`proxmox_exporter_token_name`.

## With a token of your own

Set `proxmox_exporter_manage_token: false` and give the token. Give the secret
itself, from an environment variable or a vault:

```yaml
- hosts: monitoring
  become: true
  roles:
    - role: brcak_zmaj.almir_ansible.proxmox_exporter
      vars:
        proxmox_exporter_manage_token: false
        proxmox_exporter_api_host: pve1.example.com
        proxmox_exporter_token_id: metrics@pve!exporter
        proxmox_exporter_token_secret: "{{ lookup('ansible.builtin.env', 'PVE_EXPORTER_TOKEN') }}"
```

Or give the path of a file on the exporter host that holds the secret, with
`proxmox_exporter_token_secret_file`. On a Proxmox host where the `proxmox`
role created the token, the default path already points at its secret.

The token needs `PVEAuditor` on `/`. With privilege separation, give that role
to the token as well as to its user. The `proxmox` role's `proxmox_users`,
`proxmox_tokens` and `proxmox_acls` can create such a token.

## Variables

| Variable | Default | Description |
|---|---|---|
| `proxmox_exporter_version` | `v1.15.0` | Release to install |
| `proxmox_exporter_manage_token` | `true` | Create the service account and token on this host |
| `proxmox_exporter_token_user` | `pve-exporter@pve` | The service account |
| `proxmox_exporter_token_name` | `exporter` | The token's name |
| `proxmox_exporter_token_id` | `<user>!<name>` | The token the exporter uses |
| `proxmox_exporter_token_secret` | `""` | The secret; takes precedence over the file |
| `proxmox_exporter_token_secret_file` | `/etc/pve/priv/tokens/<user>.<token>.token` | A file on the host holding the secret; the default is where the `proxmox` role saves the secret of `proxmox_exporter_token_id` |
| `proxmox_exporter_api_host` | `localhost` | Proxmox API host |
| `proxmox_exporter_api_port` | `8006` | |
| `proxmox_exporter_insecure_skip_verify` | `true` | Accept the self-signed certificate of a fresh Proxmox host |
| `proxmox_exporter_listen_address` | `:9221` | |
| `proxmox_exporter_metrics_path` | `/metrics` | |

Metrics: `http://<host>:9221/metrics`.

## Tags

`proxmox_exporter`.

## Upgrading from 1.x

The token is now created by the role unless `proxmox_exporter_manage_token` is
false. A token made before with the `proxmox` role and the old secret directory
`/root/pve-tokens` still works. Set `proxmox_exporter_manage_token: false` and
point `proxmox_exporter_token_id` and `proxmox_exporter_token_secret_file` at it.

## License

GPL-3.0-or-later
