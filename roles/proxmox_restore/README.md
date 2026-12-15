# Ansible role: proxmox_restore

Restores Proxmox VE virtual machines and containers. Each entry restores a
guest in one of three ways:
- from a vzdump or Proxmox Backup Server backup;
- from the newest backup of a guest;
- by rolling a guest back to one of its snapshots.

A guest can be restored as a copy under a new ID, with new MAC addresses, a new
name and other resources, or put back in place of the original.

The role also has task files that:
- list the backups and snapshots a node can restore;
- save guest configurations on the controller;
- recreate missing guests from those saved configurations.

The role carries out actions; it does not describe a desired state. Every
listed guest is restored each time it runs.

## In a playbook

```yaml
- hosts: pve1
  become: true
  roles:
    - role: brcak_zmaj.almir_ansible.proxmox_restore
      vars:
        proxmox_restore_guests:
          - from_vmid: 104          # the newest backup of 104 ...
            vmid: auto              # ... as a new guest with the next free ID
            name: web-restore-test
            storage: local-zfs
            start: true
          - archive: vzdump-qemu-146-2026_01_01-00_00_00.vma.zst
            overwrite: true         # replace the existing guest 146
          - vmid: 200
            snapshot: before-upgrade
```

## Guest entries

Each entry has exactly one source:

| Key | Description |
|---|---|
| `archive` | A backup: a volume ID (`local:backup/...`, `pbs:backup/vm/104/...`), an absolute path, or a file name inside `proxmox_restore_backup_dir` |
| `from_vmid` | The newest backup of this guest on `backup_storage` |
| `snapshot` | A snapshot of the guest `vmid`, rolled back in place |

Settings, all optional:

| Key | Default | Description |
|---|---|---|
| `vmid` | the ID in the backup | The target ID; `auto` takes the next free one |
| `backup_storage` | `proxmox_restore_backup_storage` (`local`) | Where `from_vmid` looks |
| `storage` | as in the backup | Storage for the restored disks |
| `pool` | | Resource pool to add the guest to |
| `name` | from the backup | New name (the hostname for a container) |
| `unique` | true when the ID changes | New MAC addresses, so the copy can run next to the original |
| `overwrite` | `false` | Required to replace an existing guest; it is stopped first |
| `allow_identity_mismatch` | `false` | Required (Proxmox VE 9.3 and later) to overwrite a guest with a backup of a different guest |
| `bwlimit` | | Bandwidth limit in KiB/s |
| `live_restore` | `false` | Start a VM while it is restored from Proxmox Backup Server |
| `start` | `proxmox_restore_start` (`false`) | Start the guest afterwards |

The role checks each entry before it changes anything:
- An existing guest is replaced only with `overwrite: true`, only from the node
  it lives on, and only by a backup of the same type.
- A backup must be named as vzdump names it (`vzdump-qemu-...`,
  `vzdump-lxc-...`) or be a Proxmox Backup Server volume. Proxmox itself cannot
  restore a renamed file.

Rolling back follows the rules of the guest's storage. On ZFS, for example, a
guest rolls back only to its newest snapshot. Proxmox stops with a message
that names the problem.

## Listing backups and snapshots

`tasks_from: list` prints the backups on every active backup storage of the
node, oldest first, and the snapshots of the node's guests. It also sets two
facts for later tasks: `proxmox_restore_backups` (the storage content entries)
and `proxmox_restore_snapshots`.

| Variable | Default | Description |
|---|---|---|
| `proxmox_restore_list_storages` | `[]` | Storages to search; empty: all |
| `proxmox_restore_list_vmids` | `[]` | Guests to show; empty: all |
| `proxmox_restore_list_snapshots` | `true` | Also list snapshots |

## Saving and recreating guest configurations

`tasks_from: export_configs` copies each guest's configuration file from
`/etc/pve` to the controller, as
`<proxmox_restore_config_dir>/<inventory_hostname>/{qemu-server,lxc}/<vmid>.conf`.

`tasks_from: import_configs` puts back the configurations of guests that do not
exist in the cluster. Use it after reinstalling a node whose guest storage
survived. Guests that exist are left alone. To import the files saved from
another node, set `proxmox_restore_config_source` to that node's inventory
name.

These copy configuration files only, not disks. A recreated guest works when
the storage named in its configuration is there with the disks on it.

## Clusters

The role works on standalone nodes and in clusters:
- It reads the cluster's guest list, so a new ID is free across the cluster.
- A guest on another node is never overwritten from this one.
- In a cluster, run a restore on one node only.

## Upgrading from 1.x

This role replaces `proxmox_restore_snapshot`:
- `proxmox_restore_snapshot_guests` is now `proxmox_restore_guests`;
- `proxmox_restore_snapshot_backup_path` is now `proxmox_restore_backup_dir`.

Guests are no longer started by default; set `start: true` in an entry or
`proxmox_restore_start: true`. `vmid` may now be left out (the ID in the
backup) or set to `auto`.

## License

GPL-3.0-or-later
