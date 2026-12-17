# Ansible role: docker_tuning

Settings for a host running Docker Engine: container log rotation, containers
that survive a daemon restart, and the few kernel limits that containers run
into. It does not install Docker.

## Example

```yaml
- hosts: docker_hosts
  become: true
  roles:
    - role: brcak_zmaj.almir_ansible.docker_tuning
```

## Variables

| Variable | Default | Description |
|---|---|---|
| `docker_tuning_log_driver` | `local` | Log driver; `""` leaves logging as it is |
| `docker_tuning_log_options` | 10 MB, 3 files | Options for the log driver |
| `docker_tuning_live_restore` | `true` | Keep containers running while the daemon restarts |
| `docker_tuning_daemon_options` | `{}` | More `daemon.json` keys |
| `docker_tuning_restart` | `true` | Restart Docker when `daemon.json` changes |
| `docker_tuning_sysctl` | see below | Kernel settings; `{}` leaves the kernel alone |
| `docker_tuning_motd_enabled` | `true` | Also deploy the `motd` role's login banner |

| Kernel setting | Value | Why |
|---|---|---|
| `fs.inotify.max_user_instances` | 8192 | Shared by all containers; the default is often 128 |
| `fs.inotify.max_user_watches` | 1048576 | File watchers in containers |
| `vm.max_map_count` | 1048576 | Elasticsearch, OpenSearch and similar |
| `net.netfilter.nf_conntrack_max` | 262144 | A full table drops connections |

Set `docker_tuning_sysctl` to your own dictionary to change them; it replaces
the whole list.

## What happens to Docker

`daemon.json` keeps the keys the role does not manage, and the old file is
backed up next to it. When it changes, the role reloads Docker to turn live
restore on, then restarts it, so running containers keep running. A new log
driver applies to containers created afterwards.

Some distributions start `dockerd` with flags, for example Fedora's
`moby-engine`. A setting given as a flag is left to the flag, because Docker
does not start when it is set in both places.

Swarm nodes get no live restore, which Swarm does not support.

## Upgrading from the earlier role

The `sysctl_*`, `rhel_*` variables are gone; use `docker_tuning_sysctl`. On
RHEL family hosts the earlier role added lines to `/etc/sysctl.conf` and
`/etc/security/limits.conf`. Remove them by hand: `/etc/sysctl.conf` overrides
the new file.

## Requirements

Debian 12 and 13, Ubuntu 22.04 and newer, RHEL family 9 and newer, and Fedora,
with systemd. Docker installed from a snap is not supported. Needs
`community.general`.

## Tags

`docker_tuning`, `sysctl`, `daemon`.
