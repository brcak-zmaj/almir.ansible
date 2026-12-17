# proxmox_datacenter_manager

Configures a Proxmox Datacenter Manager (PDM) host: its package repository, the
guest agent, time zone, the remotes it manages, users and access rules, and its
subscription key pool. Every part is optional and idempotent, and supports check mode.

Debian 13 (trixie), PDM 1.x, Ansible 2.16 or newer.

## API token

The repository and guest agent tasks need only SSH access. Everything else
(time zone, remotes, users, access rules, keys) goes through the PDM's REST API, and
the PDM has no way to create the first API token from the command line. **Create the
token once, by hand, before the first run.** The role never creates or stores one.

1. In the PDM web UI, **Access Control > User Management**: add a dedicated user in
   the `pdm` realm, for example `ansible@pdm`. Do not use `root@pam`.
2. **Access Control > API Tokens**: add a token for that user, for example
   `ansible@pdm!automation`. Copy the secret now; it is shown once.
3. **Access Control > Permissions**: add a permission for **both** the user and the
   token. A token's rights are the intersection of its own and its user's, so one
   without the other gives 403. `Administrator` on `/` does everything this role
   does and is the only one tested. The API documents these privileges for the parts,
   so narrower rights should work if you use only some of them:

   | Role part | Needs |
   |---|---|
   | Remotes | `Resource.Modify` on `/resource` |
   | Users, access rules | `Access.Modify` on `/access` |
   | Subscription keys, time zone | `System.Modify` on `/system` |

4. Give the role the token as `user@realm!name:secret` and keep it out of the
   playbook and out of git: an environment variable, a Semaphore secret or Ansible
   Vault.

```yaml
proxmox_datacenter_manager_api_token: "{{ lookup('ansible.builtin.env', 'PDM_API_TOKEN') }}"
```

The role checks that the PDM accepts the token before it changes anything, and
stops with a clear message if not. API tasks hide their output (`no_log`), because
their requests carry the token: set `proxmox_datacenter_manager_no_log: false` only
while debugging, and never in a shared log.

## Variables

| Variable | Default | |
|---|---|---|
| `proxmox_datacenter_manager_repository` | `no-subscription` | `enterprise` (needs a subscription), `no-subscription` or `test` |
| `proxmox_datacenter_manager_guest_agent` | `true` | Install and start `qemu-guest-agent` when the host is a VM |
| `proxmox_datacenter_manager_api_token` | `""` | See above. Required only for the parts below |
| `proxmox_datacenter_manager_api_url` | `https://localhost:8443` | The role runs on the PDM host itself |
| `proxmox_datacenter_manager_no_log` | `true` | Hide API task output |
| `proxmox_datacenter_manager_timezone` | `""` | For example `Europe/Berlin`. Empty leaves it alone |
| `proxmox_datacenter_manager_remotes` | `[]` | Hosts and clusters to manage, below |
| `proxmox_datacenter_manager_remotes_prune` | `false` | Remove remotes that are not listed |
| `proxmox_datacenter_manager_remotes_delete_token` | `false` | When a remote is removed, also delete the API token the PDM made on it |
| `proxmox_datacenter_manager_remote_discover_fingerprints` | `false` | Read missing certificate fingerprints from the nodes (trust on first use) |
| `proxmox_datacenter_manager_users` | `[]` | Below |
| `proxmox_datacenter_manager_acls` | `[]` | Below |
| `proxmox_datacenter_manager_subscription_keys` | `[]` | Keys to have in the pool; none is ever removed |

## Repositories

Exactly one Proxmox repository is active, as in the Datacenter Manager documentation:
`enterprise` (needs a subscription; the installer's default), `no-subscription` (free)
or `test` (newest packages, not for production). The role writes
`/etc/apt/sources.list.d/pdm-<name>.sources` for the one you choose and removes the
other two. The Debian base repositories are not touched. The documentation suggests
the free and test repositories in a file called `proxmox.sources`: if you already
made that file by hand, delete it, or its repository stays active next to the one
the role writes.

## How a remote gets connected

Nothing has to be prepared on the host you add. For each entry the role does this:

1. Ansible connects over SSH to the **PDM host only**, and runs the API calls there
   against `https://localhost:8443`, signed with your PDM API token.
2. It tells the PDM the remote's node addresses and certificate fingerprints, a
   login on the remote (`authid` and `secret`, for example `root@pam` and its
   password) and a token name (`create_token`).
3. **The PDM itself** logs in to the remote's API (port 8006) with that login,
   creates an API token with that name there (for example `root@pam!pdm`), and
   saves only the token. The password is used once and is not kept. The token is
   created without privilege separation, so it has the full rights of the login:
   use a less privileged login than root if the PDM does not need all of it.
4. From then on the PDM talks to the remote with that token. The role never
   connects to the remote hosts itself.

You can also create the token on the remote yourself and give the role
`authid: user@realm!name` and its `secret` without `create_token`. That is how a
remote added by hand in the web UI is stored. The role's own tests use
`create_token`.

## Remotes

```yaml
proxmox_datacenter_manager_remote_discover_fingerprints: true
proxmox_datacenter_manager_remotes:
  - id: site-a                  # the name in the PDM
    nodes:                      # every node of a cluster, or the one host
      - {hostname: 192.0.2.11}
      - {hostname: 192.0.2.12, fingerprint: "AA:BB:...:FF"}
    authid: root@pam
    secret: "{{ lookup('ansible.builtin.env', 'SITE_A_ROOT_PASSWORD') }}"
    create_token: pdm           # the PDM makes its own API token on the remote and keeps only that
  - id: backup
    type: pbs
    nodes: [{hostname: 192.0.2.40}]
    authid: pdm@pbs!pdm         # or an API token you made, with its secret below
    secret: "{{ lookup('ansible.builtin.env', 'PBS_TOKEN_SECRET') }}"
```

- **`create_token`** is the easy way, described above. The token name must not exist
  on the remote yet, or adding fails with "Token already exists". Removing a remote
  leaves its token on the remote unless `remotes_delete_token` is `true`: set that
  when you remove or prune remotes you will add again, or delete the token yourself
  (`pveum user token remove root@pam pdm`).
- **`secret`** is used only when the remote is added. An existing remote is never
  changed by a new secret; remove and re-add it to rotate credentials.
- A listed remote is compared by its node list and `disable`. Setting `disable: true`
  pauses a remote. Omitting `disable` means enabled.
- **Fingerprints**: give them for every node, or turn on
  `remote_discover_fingerprints` to read the ones that are missing. That trusts
  whatever answers at that address at that moment. Leave it off if you cannot vouch
  for the network.
- `state: absent` removes a remote. Remotes not in the list are left alone unless
  `remotes_prune` is `true`.

## Users and access rules

```yaml
proxmox_datacenter_manager_users:
  - userid: ops@pdm
    comment: Operators
    email: ops@example.com
    password: "{{ lookup('ansible.builtin.env', 'OPS_PASSWORD') }}"   # pdm realm only, set when created
proxmox_datacenter_manager_acls:
  - {path: /resource, role: Auditor, user: ops@pdm}     # or token: user@realm!name, or group
```

Passwords are set only when a user is created; a later change of the variable does
not touch an existing password. `root@pam` cannot be removed. Rules are matched on
path, role and user, token or group, and `state: absent` removes one.

## Subscription keys

```yaml
proxmox_datacenter_manager_subscription_keys:
  - pve2c-xxxxxxxxxx
```

Missing keys are added to the PDM's pool. Assigning a key to a remote is done in the
web UI.

## Tags

`proxmox_datacenter_manager_repositories`, `_guest_agent`, `_time_zone`, `_remotes`,
`_access`, `_subscription`. The API parts also check the token, whichever tag is used.

## Check mode

Reads run in check mode. API writes cannot, so in check mode the role reports what
it would change (for example `Would add the remote site-a`) and shows it as changed.
