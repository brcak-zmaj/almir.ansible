# Ansible role: zfs

Configures an OpenZFS host:
- ARC size and other kernel module options;
- kernel memory settings;
- pool and dataset properties, including creating new pools;
- scrub and trim schedules;
- automatic snapshots with sanoid;
- one-off snapshot actions: list, create, roll back, clone and destroy.

It works on any Linux host with OpenZFS 2.1.3 or later, from a file server to a
Proxmox VE node. It does not install OpenZFS, and it never destroys a pool.

Tested on Debian 12 and 13 and Proxmox VE 9. The RedHat and Arch families are
handled where the steps differ (initramfs tool), but sanoid then has to come
from EPEL or the AUR.

## Example

```yaml
- hosts: storage
  become: true
  roles:
    - role: brcak_zmaj.almir_ansible.zfs
      vars:
        zfs_module_parameters: {zfs_txg_timeout: 5}
        zfs_pools:
          - name: tank
            properties: {autotrim: "off"}
            filesystem_properties: {compression: lz4, atime: "off"}
        zfs_datasets:
          - {name: tank/backups, properties: {recordsize: 1M, compression: zstd}}
        zfs_trim_pools: [fast]
        zfs_sanoid_enabled: true
        zfs_sanoid_datasets:
          tank/home: {use_template: production, recursive: true}
```

Every setting, with comments, is in [defaults/main.yml](defaults/main.yml).

## ARC size

| Installed memory | Minimum | Maximum |
|---|---|---|
| up to 16 GiB | 512 MiB | 512 MiB |
| up to 32 GiB | 1 GiB | 1 GiB |
| up to 64 GiB | RAM/16 | RAM/8 |
| above 64 GiB | RAM/32 | RAM/6 |

These limits leave most memory to virtual machines. On a file server, set
`zfs_arc_min_bytes` and `zfs_arc_max_bytes` yourself; `0` means the OpenZFS
default.

## Module options

| Variable | Default | Description |
|---|---|---|
| `zfs_manage_module_options` | `true` | false: module options are not touched |
| `zfs_modprobe_file` | `/etc/modprobe.d/zfs.conf` | The one file that holds them |
| `zfs_module_parameters` | `{}` | More options, e.g. `{zfs_txg_timeout: 5}`; names are checked against the loaded module |
| `zfs_obsolete_modprobe_files` | `[]` | Old option files to delete |
| `zfs_apply_runtime` | `true` | Also change the running values, so no reboot is needed |
| `zfs_update_initramfs` | `true` | Rebuild the initramfs when the options change (needed with a ZFS root) |

The role stops if another file in `/etc/modprobe.d` sets one of the options it
manages, because which value wins would then depend on file names. Delete that
file or list it in `zfs_obsolete_modprobe_files`.

## Kernel memory settings

`zfs_sysctl_settings` (default `{}`) is written to `zfs_sysctl_file`
(`/etc/sysctl.d/90-zfs.conf`) and applied; an empty dictionary removes the file.
For hosts where memory compaction stalls under ARC pressure:

```yaml
zfs_sysctl_settings:
  vm.compaction_proactiveness: 0
  vm.watermark_boost_factor: 0
  vm.compact_unevictable_allowed: 0
```

## Pools and datasets

`zfs_pools` sets pool properties and the properties of each pool's root
dataset. A pool that is not imported is created from its `vdevs`. The disks of
an existing pool are never changed. Pools are never destroyed.

```yaml
zfs_pools:
  - name: tank
    vdevs:                    # used only to create the pool
      - type: mirror
        disks: [/dev/disk/by-id/ata-DISK1, /dev/disk/by-id/ata-DISK2]
    properties: {autotrim: "off"}
    filesystem_properties: {compression: lz4, atime: "off", xattr: sa}
```

`zfs_datasets` manages datasets and volumes. `state: absent` destroys one,
together with its data:

```yaml
zfs_datasets:
  - {name: tank/backups, properties: {recordsize: 1M, quota: 2T}}
  - {name: tank/old, state: absent}
```

These use `community.general.zpool` and `community.general.zfs`. See those
modules for every vdev type and option.

In check mode a pool that does not exist yet is reported as to be created, and
its datasets and schedules are skipped.

## Scrub and trim schedules

| Variable | Default | Description |
|---|---|---|
| `zfs_scrub_manage` | `true` | false: scrubbing stays as the distribution set it up |
| `zfs_scrub_enabled` | `true` | false: no scheduled scrubs |
| `zfs_scrub_schedule` | `Sun *-*-08..14 00:24:00` | systemd calendar expression; the default is the second Sunday of the month |
| `zfs_scrub_pools` | `[]` | Pools to scrub; empty means every imported pool |
| `zfs_trim_pools` | `[]` | Pools to trim (SSD or NVMe). The role stops on a pool where no disk supports trim |
| `zfs_trim_schedule` | `Sun *-*-01..07 00:24:00` | The first Sunday of the month |

Each pool gets a timer, `zfs-scheduled-scrub@<pool>.timer` or
`zfs-scheduled-trim@<pool>.timer`. The timer starts the `zfs-scrub@` or
`zfs-trim@` service that ships with OpenZFS. Timers of pools that are no longer
listed are switched off. Check the next runs with
`systemctl list-timers 'zfs-scheduled-*'`.

Debian and Ubuntu also scrub and trim from cron. The role sets
`org.debian:periodic-scrub=disable` and `org.debian:periodic-trim=disable` on
the pools it schedules, so each pool is handled once.

`autotrim=on` (a pool property) is the continuous alternative to a trim
schedule.

## Automatic snapshots

With `zfs_sanoid_enabled: true` the role installs
[sanoid](https://github.com/jimsalterjrs/sanoid) and writes
`/etc/sanoid/sanoid.conf`. sanoid then takes and prunes snapshots on its own
timer.

| Variable | Default | Description |
|---|---|---|
| `zfs_sanoid_enabled` | `false` | Install and configure sanoid |
| `zfs_sanoid_templates` | `production`: 36 hourly, 30 daily, 3 monthly | Retention policies, named for `use_template` |
| `zfs_sanoid_datasets` | `{}` | Datasets to snapshot, each with its policy and any sanoid setting |

```yaml
zfs_sanoid_templates:
  production: {hourly: 36, daily: 30, monthly: 3, autosnap: true, autoprune: true}
  backup: {daily: 90, monthly: 12, autosnap: false, autoprune: true}
zfs_sanoid_datasets:
  tank/home: {use_template: production, recursive: true}
  tank/backups: {use_template: backup}
```

True and false become `yes` and `no` in the file. With `false` the role leaves
an installed sanoid as it is.

On Proxmox VE, do not let sanoid snapshot guest disks. Proxmox rolls a disk
back only to its latest snapshot, so a newer sanoid snapshot blocks the
rollback. Snapshot guests with Proxmox itself.

## Snapshot actions

`tasks_from: snapshot` runs one action and nothing else:

```yaml
- hosts: nas
  become: true
  tasks:
    - name: Snapshot before the upgrade
      ansible.builtin.include_role:
        name: brcak_zmaj.almir_ansible.zfs
        tasks_from: snapshot
      vars:
        zfs_snapshot_action: create
        zfs_snapshot_dataset: tank/data
        zfs_snapshot_name: before-upgrade
```

| Variable | Description |
|---|---|
| `zfs_snapshot_action` | `list`, `create`, `rollback`, `clone` or `destroy` |
| `zfs_snapshot_dataset` | The dataset or volume; empty with `list` means all of them |
| `zfs_snapshot_name` | The part after `@` |
| `zfs_snapshot_recursive` | `create`, `destroy`, `list`: include child datasets |
| `zfs_snapshot_clone_target` | `clone`: the new dataset |
| `zfs_snapshot_rollback_destroy_newer` | `rollback`: destroy newer snapshots, which ZFS otherwise refuses to roll back past |

`list` prints a table and sets the fact `zfs_snapshots`: a list of `{name,
creation, used, refer}`, oldest first. `create`, `clone` and `destroy` change
nothing when the result already exists. `rollback` and `clone` stop when the
snapshot is missing.

To get files back without rolling back, read them from
`<mountpoint>/.zfs/snapshot/<name>/`, or clone the snapshot.

## Tags

`zfs_module`, `zfs_sysctl`, `zfs_pools`, `zfs_scrub`, `zfs_trim`, `zfs_sanoid`;
`zfs` runs everything.

## Upgrading from 1.x

`zfs_auto_snapshot_keep` is gone. The role no longer edits the
`zfs-auto-snapshot` cron jobs. Use sanoid (`zfs_sanoid_*`), or keep
zfs-auto-snapshot and set its retention outside this role.

## License

GPL-3.0-or-later
