# Ansible role: virtualbox

Installs the current VirtualBox from Oracle's repository, with the headers for
the running kernel, and builds and loads the kernel module.

## Example

```yaml
- hosts: workstations
  become: true
  roles:
    - role: brcak_zmaj.almir_ansible.virtualbox
      vars:
        virtualbox_users: [alice]
```

## Variables

| Variable | Default | Description |
|---|---|---|
| `virtualbox_version` | `""` | Release series such as `7.2`; empty: the newest one |
| `virtualbox_users` | `[]` | Users added to `vboxusers`, which USB devices need |

Each run updates VirtualBox to the newest release of its series. On RHEL
family 10 the role also enables EPEL, for a library VirtualBox needs.

## Fedora releases Oracle does not cover yet

Oracle publishes its repository for a new Fedora some time after the release.
Until then the role installs RPM Fusion's `VirtualBox` package, which enables
the RPM Fusion free repository on that host, and keeps using it on later runs.

## Kernel notes

* **Secure Boot:** the module has to be signed. If it does not load, the role
  stops and says so; enroll a signing key (MOK) or turn Secure Boot off.
* **KVM:** kernels 6.12 to 6.15, and RHEL family kernels with the same change,
  let KVM claim the CPU's virtualization support at boot, so VirtualBox cannot
  start VMs. The role turns that off (`kvm.enable_virt_at_load=0`); reboot
  after the first run. Newer kernels need nothing.
* **After a kernel update:** VirtualBox rebuilds its modules at boot. If one is
  missing after the reboot, run the role again.
* **A newer kernel:** on Debian, Ubuntu and Fedora hosts using RPM Fusion, the
  packages that follow kernel updates also install the newest kernel if the host
  is behind. Reboot after that.

## Upgrading from the earlier role

The `virtualbox: true` switch and the `virtual_box_*` variables are gone. The
old repository entry is removed.

## Requirements

x86_64 with Debian 12 or newer, Ubuntu 22.04 or newer, RHEL family 9 or newer,
or Fedora. Needs `community.general`.

## Tags

`virtualbox`.
