# Ansible role: proxmox

Configures Proxmox VE nodes, standalone or clustered: APT repositories,
upgrades, packages, KSM, backup defaults, the subscription notice, ISO images,
container templates, and access control (roles, groups, users with passwords,
API tokens and permissions).

Related roles, each usable on its own: `zfs` (storage tuning, scrubs,
snapshots), `zram` (compressed swap), `proxmox_exporter` (Prometheus metrics)
and `proxmox_restore` (backups and snapshots).

Tested on Proxmox VE 9.3 (Debian 13 "trixie"): standalone nodes and three-node
clusters, on ZFS and on LVM-thin.

## Requirements

- ansible-core 2.16 or later and `community.general` 11 or later on the controller.
- Root on the nodes (connect as root or use `become: true`).
- Nothing else: access control uses `pveum` on the node, so no API credentials
  or extra Python libraries are needed.

## Example

```yaml
- hosts: proxmox
  become: true
  vars:
    proxmox_upgrade: true
    proxmox_users:
      - userid: alice@pve
        groups: [admins]
        password: "{{ lookup('ansible.builtin.env', 'ALICE_PW') }}"
    proxmox_groups:
      - {groupid: admins, comment: Administrators}
    proxmox_acls:
      - {path: /, role: Administrator, group: admins}
  roles:
    - brcak_zmaj.almir_ansible.proxmox
    - brcak_zmaj.almir_ansible.zfs        # only on ZFS hosts
    - brcak_zmaj.almir_ansible.zram
    - brcak_zmaj.almir_ansible.proxmox_exporter
```

Run `proxmox` first: it sets up the repositories the other roles install from.

## Clusters

Node settings (repositories, packages, tuning, notice, media) are applied on
every node. Access control lives in the cluster file system and is shared by all
nodes, so it is applied from one node per cluster: the first host of the play
that belongs to it. A cluster is recognised by its root certificate authority,
so several clusters, even with the same name, and standalone nodes can be in one
play. The cluster needs quorum, or the role stops.

For upgrades that reboot, run the play with `serial: 1`. The role reboots a
cluster node only when no other node of its cluster reboots in the same batch
and all nodes are online, and waits for quorum before it goes on.

## Repositories

All standard repositories are written as deb822 `.sources` files. One that is
switched off gets `Enabled: false`, as the web UI does it.

| Variable | Default |
|---|---|
| `proxmox_manage_repositories` | `true` (false: no repository file is touched) |
| `proxmox_repo_enterprise_enabled` | `false` |
| `proxmox_repo_no_subscription_enabled` | `true` |
| `proxmox_repo_test_enabled` | `false` |
| `proxmox_repo_ceph_enabled` | `false` |
| `proxmox_repo_ceph_release` | `tentacle` |
| `proxmox_repo_ceph_component` | `no-subscription` (or `enterprise`, `test`) |
| `proxmox_repo_mirror`, `proxmox_repo_enterprise_mirror`, `proxmox_debian_mirror`, `proxmox_debian_security_mirror` | the official mirrors |
| `proxmox_repo_absent_files` | `[]`, repository files to delete |

With a subscription:

```yaml
proxmox_repo_enterprise_enabled: true
proxmox_repo_no_subscription_enabled: false
```

The role stops when an enterprise repository is switched on and the node has no
active subscription, since apt would fail to read it.

For full control, replace `proxmox_repositories`, the list the files are made
from: each entry is a file name and its stanzas (`types`, `uris`, `suites`,
`components`, `signed_by`, `enabled`). Files not in the list are left alone.

## Node settings

| Variable | Default | Description |
|---|---|---|
| `proxmox_upgrade` | `false` | Full upgrade (`apt dist-upgrade`) on every run |
| `proxmox_upgrade_reboot` | `false` | Reboot when the upgrade installed a newer kernel; otherwise the pending reboot is reported. A pinned kernel (`proxmox-boot-tool kernel pin`) is respected |
| `proxmox_upgrade_reboot_timeout` | `1800` | Seconds to wait for the node to come back |
| `proxmox_manage_hosts_entry` | `false` | Keep `<ip> <fqdn> <hostname>` in `/etc/hosts`. The installer writes this line; use this after changing a node's address |
| `proxmox_node_ip` | default IPv4 address | Address for that line; set it per host when the node has several networks |
| `proxmox_system_packages` | `[]` | Extra packages |
| `proxmox_install_microcode` | `true` | `intel-microcode` or `amd64-microcode`, by CPU vendor; skipped on virtual machines |
| `proxmox_cpu_governor` | `""` | For example `performance`; empty leaves frequency scaling alone. The role stops if the host does not offer the governor |
| `proxmox_ksm_tuning_enabled` | `false` | Tune `ksmtuned` by installed memory (`proxmox_ksm_tiers`) |
| `proxmox_vzdump_options` | `{}` | Keys for `/etc/vzdump.conf`, for example `{bwlimit: 35000, ionice: 5}` |
| `proxmox_remove_subscription_notice` | `false` | Patch out the "No valid subscription" dialog, also after upgrades. `false` restores the packaged file. A file changed by another tool is restored first |

## ISO images and container templates

These live on node storage, so they are handled per node. On storage shared by
several nodes, set them for one node only.

| Variable | Default | Description |
|---|---|---|
| `proxmox_iso_dir` | `/var/lib/vz/template/iso` | |
| `proxmox_iso_urls` | `[]` | ISO URLs to download. An image already in `proxmox_iso_dir` under the URL's file name is not downloaded again |
| `proxmox_iso_catalog` | `[]` | `{name, url}` entries to choose from by name, for example in a job survey |
| `proxmox_iso_selected_names` | `[]` | Chosen names; when set they replace `proxmox_iso_urls` |
| `proxmox_iso_remove` | `[]` | File names to delete |
| `proxmox_lxc_storage` | `local` | Storage for templates |
| `proxmox_lxc_templates` | `[]` | Exact names from `pveam available` |
| `proxmox_lxc_template_families` | `[]` | For example `debian-13-standard`: the newest version for the node's architecture. When set it replaces `proxmox_lxc_templates` |
| `proxmox_lxc_remove` | `[]` | Template file names to delete |

## Access control

Only what is listed is managed; nothing else is touched. Removal needs an
explicit `state: absent`. `root@pam` cannot be removed.

```yaml
proxmox_roles:
  - {roleid: GuestOperator, privs: [VM.Audit, VM.PowerMgmt, VM.Console]}

proxmox_groups:
  - {groupid: admins, comment: Administrators}
  - {groupid: auditors, comment: Read-only}

proxmox_users:
  - userid: alice@pve
    groups: [admins]
    comment: Alice                # also email, firstname, lastname, enable, expire
    password: "{{ lookup('ansible.builtin.env', 'ALICE_PW') }}"
    update_password: true        # keep the password as given (default: set it only on creation)
  - userid: terraform@pve        # no password: API token only
    groups: [admins]
  - {userid: bob@pve, state: absent}

proxmox_tokens:
  - {userid: terraform@pve, tokenid: automation, privsep: false, comment: Terraform}
  - {userid: alice@pve, tokenid: readonly, privsep: true}

proxmox_acls:
  - {path: /, role: Administrator, group: admins}
  - {path: /, role: PVEAuditor, group: auditors}
  - {path: /, role: PVEAuditor, token: 'alice@pve!readonly'}
  - {path: /vms/100, role: GuestOperator, user: carol@pve, propagate: false}
```

- Each permission names exactly one of `user`, `group` or `token`.
- A token with `privsep: false` has all the rights of its user. With
  `privsep: true` (the default) it has only the rights granted to both the
  token and its user, so grant the token its own permissions.
- Passwords can be set for the `pve` and `pam` realms. They go to `pveum` over
  standard input, never on a command line. With `update_password: true` the
  stored hash is compared on the node, and the password is changed only when it
  differs. Keep passwords in the environment or a vault.
- Proxmox shows a token secret only once, so the role saves it in
  `proxmox_token_secret_dir` (`/etc/pve/priv/tokens`), readable by root only,
  as `<userid>.<tokenid>.token`. That directory is in the cluster file system,
  so every node of the cluster can read it. To replace a token, delete it
  (`state: absent`) and add it again.
- Removing a user also removes its tokens, its permissions and the saved
  secrets. (Proxmox itself would keep the secrets of a deleted user's tokens.)
- Token IDs start with a letter and are at least two characters long.

The access tasks can also be used alone:

```yaml
- ansible.builtin.include_role:
    name: brcak_zmaj.almir_ansible.proxmox
    tasks_from: access.yml
```

## Tags

`proxmox_repositories`, `proxmox_upgrade`, `proxmox_host`, `proxmox_ksm`,
`proxmox_vzdump`, `proxmox_subscription_notice`, `proxmox_media`,
`proxmox_access`; `proxmox` runs everything.

## Upgrading from 1.x

Version 2.0.0 split this role and gave its variables the `proxmox_` prefix.

- ZFS tuning and scrubs moved to the `zfs` role. Its options file is
  `/etc/modprobe.d/zfs.conf`; list the old `/etc/modprobe.d/99-xs-zfsarc.conf`
  in `zfs_obsolete_modprobe_files`. Remove the old root cron jobs "ZFS scrub
  (second Sunday of month)" and "Adjust zfs-auto-snapshot ..." and
  `/etc/sysctl.d/99-proxmox-compaction.conf` yourself.
- `/etc/hosts` is no longer managed unless `proxmox_manage_hosts_entry: true`.
- GPU passthrough was removed: it depends on one machine's hardware. Keep it in
  your playbook.
- The exporter moved to `proxmox_exporter`, guest configuration restore to
  `proxmox_restore`. VM option presets were removed.
- `pve_repo_type` became the `proxmox_repo_*_enabled` switches.
- `tmpdir`, `bwlimit`, `ionice` became `proxmox_vzdump_options`.
- `pve_set_cpu` and `pve_cpu_governor` became `proxmox_cpu_governor`.
- `pve_system_packages` became `proxmox_system_packages`, now empty by default.
- KSM tuning is off unless `proxmox_ksm_tuning_enabled: true`.
- The subscription notice stays unless `proxmox_remove_subscription_notice:
  true`. Remove the old `/etc/cron.daily/pve-subscribe-fix` and
  `/etc/apt/apt.conf.d/pve-subscribe-box` yourself.

## License

GPL-3.0-or-later
