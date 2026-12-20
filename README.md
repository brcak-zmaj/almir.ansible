<img src="https://raw.githubusercontent.com/ansible/logos/main/community-logo/Ansible-Community-Logo-RGB-Black.png" width="250" alt="Ansible Logo" />

# Ansible Collection for Brcak Zmaj - Almir

[![Ansible Collection](https://img.shields.io/badge/brcak.zmaj-brightgreen)](https://galaxy.ansible.com/ui/repo/published/brcak_zmaj/almir_ansible)
[![GitHub Last Commit](https://img.shields.io/github/last-commit/brcak-zmaj/almir.ansible)](https://github.com/brcak-zmaj/almir.ansible/commits)
[![GitHub Contributors](https://img.shields.io/github/contributors/brcak-zmaj/almir.ansible)](https://github.com/brcak-zmaj/almir.ansible/graphs/contributors)

## How This Is Tested

[![CI](https://github.com/brcak-zmaj/almir.ansible/actions/workflows/ci.yml/badge.svg)](https://github.com/brcak-zmaj/almir.ansible/actions/workflows/ci.yml)

Every push runs `ansible-lint` and a [Molecule](https://docs.ansible.com/projects/molecule/)
test. Molecule applies `motd`, `cifs_utils`, `astral_uv`, `debloat` and
`mullvad_browser` to Debian 13, Ubuntu 24.04, Rocky Linux 9 and Fedora 45
containers, and `google_earth` to the Debian and Ubuntu ones, then applies them
again and expects no changes. Roles that need a
real kernel or running services are not covered by these tests.

To run the same checks locally (needs Docker):

```bash
pip install -r .github/requirements.txt
ansible-galaxy collection install . --force
ansible-lint
molecule test
```

## Ansible Version Compatibility

The collection is tested and supported with `ansible-core >= 2.16`.

## Installing the Collection

```shell
ansible-galaxy collection install brcak_zmaj.almir_ansible
```

## Roles Included in the Collection

### System Management & Tuning

| Role | Description |
|------|-------------|
| `debloat` | Removes preinstalled apps from Debian and RHEL family systems, and stops if that would take unlisted packages along |
| `motd` | Deploys a login banner (MOTD) |
| `my_pc_setup` | Configures development workstations with packages, mountpoints, and appearance |
| `pc_tuning` | System tuning and kernel optimization for desktops/workstations |
| `cifs_utils` | Manages CIFS/SMB mount utilities for network file sharing |
| `zram` | Configures compressed RAM swap using systemd zram-generator |
| `zfs` | OpenZFS on any Linux host: ARC and module options, pools and datasets, scrub and trim schedules, sanoid snapshots, snapshot actions |

### Database Tuning

| Role | Description |
|------|-------------|
| `mysql_tuning` | Kernel parameter optimization for MySQL database servers |
| `postgresql_tuning` | Kernel parameter optimization for PostgreSQL database servers |

### Container & Virtualization

| Role | Description |
|------|-------------|
| `docker_tuning` | Docker hosts: container log rotation, live restore and the kernel limits containers run into |
| `proxmox_datacenter_manager` | Proxmox Datacenter Manager: repository, guest agent, time zone, remotes, users, access rules and subscription keys |
| `proxmox` | Proxmox VE node or cluster: repositories, upgrades, packages, ISO images and templates, users, groups, roles, API tokens and permissions |
| `proxmox_restore` | Restore Proxmox VE guests from backups or snapshots, under the same or a new ID; list backups; save and recreate guest configurations |
| `proxmox_snapshot` | Snapshot Proxmox VE VMs and containers with a description and memory; roll back, delete and list; checks every guest before changing any, for use around a change with `block`/`rescue` |
| `virtualbox` | Installs the current VirtualBox and builds its kernel modules |

### Monitoring & Exporters

| Role | Description |
|------|-------------|
| `netdata` | Deploys Netdata monitoring agent with alerting and notifications |
| `nvidia_exporter` | NVIDIA GPU metrics for Prometheus with nvidia_gpu_exporter |
| `proxmox_exporter` | Prometheus exporter for Proxmox VE, with its own read-only service account and API token |
| `nut` | Network UPS Tools for UPS monitoring and automated shutdown |

### Application Deployment

| Role | Description |
|------|-------------|
| `google_earth` | Installs Google Earth on target systems |
| `olivetin` | OliveTin web interface with buttons for shell commands, with optional Semaphore templates as buttons |
| `kiwix` | Kiwix offline reader or server (package, Flatpak or Docker) with scheduled ZIM downloads |
| `mullvad_browser` | Installs Mullvad Browser, the privacy-focused browser from Mullvad VPN and the Tor Project |
| `astral_uv` | Fast Python package manager written in Rust |

### Embedded & IoT

| Role | Description |
|------|-------------|
| `raspberry_pi` | Comprehensive Raspberry Pi configuration (3, 4, 5) |

### Geospatial

| Role | Description |
|------|-------------|
| `geospatial_data` | Installs QGIS, Marble, Viking and downloads offline map datasets |

## A Proxmox VE Node

The Proxmox roles are independent, and each works on a standalone node or a
cluster. A typical node playbook:

```yaml
- hosts: proxmox
  become: true
  roles:
    - brcak_zmaj.almir_ansible.proxmox          # repositories, packages, accounts
    - brcak_zmaj.almir_ansible.zfs              # only on hosts with OpenZFS
    - brcak_zmaj.almir_ansible.zram
    - brcak_zmaj.almir_ansible.proxmox_exporter
```

## Contributing

Contributions are welcome via GitHub pull requests and issues:

- Submit bugs and feature requests
- Review and submit source code changes
- Add new roles and modules

## License

GPL-3.0-or-later

> Note: This is my personal repository. The license you receive is from me, not my employer. `my_pc_setup` is a redacted version of my own setup - contact ansible@th2h2f0rt1.33mail.com for the full version or custom roles.

## Support

For issues, questions, or contributions, please use the [GitHub Issues](https://github.com/brcak-zmaj/almir.ansible/issues) page.


## Stats

![Alt](https://repobeats.axiom.co/api/embed/7a7fe37d43ef2cab7bdbc23ba8c5cfe3cfbdf832.svg "Repobeats analytics image")