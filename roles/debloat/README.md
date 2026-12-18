# Ansible Role - System Debloat

Removes unwanted packages and Flatpak apps from Fedora, RHEL-family, Debian and Ubuntu systems.

**Check the list before you run it.** The defaults remove Firefox, GNOME and KDE games and apps, Cockpit, Podman and Toolbox (RHEL family), open-vm-tools, and LibreOffice and GNOME language packs for several non-English languages. The full lists are in [`defaults/main.yml`](defaults/main.yml).

## Requirements

- Ansible 2.16 or newer, with `community.general` (installed with this collection)
- `become: true`

Tested on Fedora 45, Debian 12 and 13, Ubuntu 24.04 and 26.04, and Rocky Linux 9 and 10.

## Quick start

Preview first, then run:

```yaml
- name: Remove system bloat
  hosts: all
  become: true
  roles:
    - role: brcak_zmaj.almir_ansible.debloat
      vars:
        debloat_debug: true   # print the packages found
        debloat_keep_packages:
          - firefox
          - firefox-langpacks
```

```bash
ansible-playbook debloat.yml --check
```

## Packages that depend on each other

Removing a package also removes everything that needs it. If that would take something you did not list, **the role removes nothing** and names the extra packages:

```
Nothing was removed. These unlisted packages depend on listed ones and would go too: cockpit.
```

Then choose one:

- set `debloat_remove_dependents: true` to remove them as well
- add them to `debloat_extra_packages`
- add the package they depend on to `debloat_keep_packages`

A package in `debloat_keep_packages` is never removed, even with `debloat_remove_dependents: true`.

**Debian desktops stop here**, because bundle packages such as `gnome-core` or `task-kde-desktop` depend on listed apps. Setting `debloat_remove_dependents: true` removes the bundles and leaves the desktop in place. A later `apt autoremove` then also clears leftovers such as themes, fonts and plugins of removed apps; check its list first.

## Variables

| Variable | Default | Purpose |
|---|---|---|
| `debloat_keep_packages` | `[]` | Never remove these |
| `debloat_extra_packages` | `[]` | Remove these too (`*` wildcards work) |
| `debloat_remove_dependents` | `false` | Also remove unlisted packages that depend on listed ones |
| `debloat_extra_flatpaks` | `[]` | Flatpak app IDs to remove |
| `debloat_flatpak_user` | `almir` | User whose per-user Flatpaks are removed; skipped if empty or no such user |
| `debloat_motd_enabled` | `true` | Also run the `motd` role, which **replaces `/etc/motd`** |
| `debloat_debug` | `false` | Print the packages found |

To change the built-in lists, override `debloat_common_debloat`, `debloat_redhat_debloat`, `debloat_debian_debloat`, `debloat_language_packs` or `debloat_uninstall_flatpak_packages`.

## Notes

- Only installed packages are touched, so re-running is safe.
- Dependencies left unused are not auto-removed.
- Snap packages are not handled (on Ubuntu, the Firefox snap stays).

## License

GPL-3.0-or-later

## Author Information

> Note: I am providing code in the repository to you under an open source license. Because this is my personal repository, the license you receive to my code is from me and not my employer.

This role is maintained as part of the `brcak_zmaj.almir_ansible` collection.
- Almir Zohorovic

## Support

For issues, questions, or contributions, please use the [GitHub Issues](https://github.com/brcak-zmaj/almir.ansible/issues) page.


## Stats

![Alt](https://repobeats.axiom.co/api/embed/7a7fe37d43ef2cab7bdbc23ba8c5cfe3cfbdf832.svg "Repobeats analytics image")
