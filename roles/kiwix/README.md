<img src="https://kiwix.org/wp-content/uploads/2023/08/Kiwix-horizontal-logo-1.svg" width="250" height="156" alt="Playbook Logo" />

# Ansible Role - Kiwix

Installs Kiwix (offline Wikipedia and friends) and two scripts that find, download and update ZIM files.

## Install methods

| `kiwix_install_method` | What you get | Default on |
|---|---|---|
| `package` | The distribution's `kiwix-desktop` app | Fedora, Debian, Ubuntu, Arch |
| `flatpak` | `kiwix-desktop` from Flathub | RHEL, Rocky, Alma (no package exists) |
| `docker` | `kiwix-serve`, a web server for your ZIM files | - |

Re-running the role upgrades to the newest version the chosen source offers; Flathub can trail upstream releases. Debian 12 and Ubuntu 24.04 ship Kiwix 2.3, which does not list the files in the ZIM directory by itself; open them from the app, or use `flatpak`.

The role installs what each method needs (Flatpak, or Docker from the distribution). RHEL and its clones do not package Docker, so [install Docker CE](https://docs.docker.com/engine/install/) there first.

## Requirements

- Ansible 2.16 or newer, with `community.general` 11+ and `community.docker` (installed with this collection)
- `become: true`
- The user in `kiwix_user` must already exist on the target

Tested on Fedora 45, Debian 12 and 13, Ubuntu 24.04 and 26.04, Rocky Linux 9 and 10, and Arch Linux.

## Quick start

```yaml
- name: Install Kiwix
  hosts: kiwix
  become: true
  roles:
    - role: brcak_zmaj.almir_ansible.kiwix
      vars:
        kiwix_user: alice
```

## Getting ZIM files

The role does not download ZIM files. Run the scripts on the target (by default in `/home/<kiwix_user>/kiwix`):

```bash
./kiwix_zim_fetcher.sh      # interactive: pick language, category and type
./kiwix_zim_sync.sh sync    # download, and replace older versions
./kiwix_zim_sync.sh verify  # check that downloads are complete
./kiwix_zim_sync.sh -h      # all commands and options
```

An old file is deleted only after its replacement has downloaded completely. Files that no longer exist on the Kiwix server are never deleted.

### Using files you already have

- `kiwix_local_urls_file`: a `zim_urls.txt` on the Ansible controller, copied to the target.
- `kiwix_zim_source_custom`: a directory on the target whose ZIM files are copied into the ZIM directory.

## Docker

The server needs at least one ZIM file. On a fresh install the role stops short of starting it: download a file, then run the role again. Run it again after adding files, too, and the container is recreated to include them.

```yaml
- name: Serve ZIM files with Docker
  hosts: kiwix
  become: true
  roles:
    - role: brcak_zmaj.almir_ansible.kiwix
      vars:
        kiwix_install_method: docker
        kiwix_docker_port: 9090
        kiwix_enable_cron: true
```

The server has no login. Anyone who can reach the port can read your files.

## Scheduled updates

`kiwix_enable_cron: true` adds a job to root's crontab that runs `kiwix_zim_sync.sh sync -a` as `kiwix_user` (Sundays at 03:00) and logs to `/var/log/kiwix.log`. With Docker it restarts the container afterwards.

## Variables

| Variable | Default | Purpose |
|---|---|---|
| `kiwix_user` | `almir` | Owner of the files and desktop settings |
| `kiwix_home` | `/home/<kiwix_user>` | That user's home directory |
| `kiwix_install_path` | `<kiwix_home>/kiwix` | Scripts and the `zim_files` directory |
| `kiwix_install_method` | see above | `package`, `flatpak` or `docker` |
| `kiwix_deploy_config` | `true` | Point the desktop app at the ZIM directory (other settings are kept) |
| `kiwix_local_urls_file` | unset | URL list on the controller |
| `kiwix_zim_source_custom` | unset | ZIM directory on the target to copy from |
| `kiwix_enable_cron` | `false` | Scheduled sync |
| `kiwix_cron_schedule` | `0 3 * * 0` | When it runs |
| `kiwix_docker_port` | `8080` | Server port |
| `kiwix_docker_version` | `latest` | `kiwix-serve` image tag |
| `kiwix_uninstall` | `false` | Remove Kiwix and the cron job |

Docker memory, CPU, container and network settings are in [`defaults/main.yml`](defaults/main.yml).

With `flatpak`, the app is sandboxed, so the role grants it access to the ZIM directory only.

## Uninstall

Run with `kiwix_uninstall: true` and the same `kiwix_install_method`. ZIM files and scripts are left in place.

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
