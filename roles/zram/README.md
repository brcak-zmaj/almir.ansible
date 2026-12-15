# Ansible role: zram

Compressed swap in memory with zram, set up through systemd's
`zram-generator`. Swapped pages stay in RAM, compressed about 2-3:1, so swap is
fast and causes no disk wear.

## Example

```yaml
- hosts: all
  become: true
  roles:
    - role: brcak_zmaj.almir_ansible.zram
      vars:
        zram_size: "min(ram / 2, 4096)"
        zram_compression_algorithm: lz4
```

## Variables

| Variable | Default | Description |
|---|---|---|
| `zram_enabled` | `true` | false: the role does nothing (an existing device is left alone) |
| `zram_size` | `min(ram, 8192)` | Size formula; `ram` is the memory in MiB |
| `zram_compression_algorithm` | `""` | `lz4`, `zstd`, `lzo-rle`; empty: kernel default |
| `zram_swap_priority` | `100` | Higher than disk swap, so zram is used first |
| `zram_host_memory_limit` | `none` | MiB: no zram on hosts with more memory than this |
| `zram_device_name` | `zram0` | |
| `zram_kubelet_swap_acknowledged` | `false` | See below |

## Changing the size or algorithm

A new device is started right away. A device in use keeps its settings until
the next boot, and the role says so: recreating it would move all its swapped
pages back into memory at once. Each run makes sure the zram swap is on.

## Kubernetes nodes

kubelet refuses to start while swap is on, unless its configuration allows
swap. On a host with `/var/lib/kubelet/config.yaml` the role stops unless that
file sets `failSwapOn: false`, or `zram_kubelet_swap_acknowledged` is true.

## Proxmox VE and ZFS

zram works next to ZFS: it is a plain swap device and does not use the ARC.
Do not put swap on a ZFS volume, which can deadlock under memory pressure.

## Requirements

A systemd distribution with zram in the kernel: Debian 11-13, Ubuntu
20.04-24.04, Fedora, RHEL 8-9 and Proxmox VE. On minimal Ubuntu cloud images
the role installs `linux-modules-extra` for the zram module.

The host must be able to install packages: `apt update` has to succeed. A
Proxmox VE node without a subscription fails it until its repositories are
set (the enterprise ones answer 401), so apply the `proxmox` role first there.

## Tags

`zram`.

## License

GPL-3.0-or-later. This is my personal repository; the license you receive is
from me, not my employer.
