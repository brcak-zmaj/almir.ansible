<p align="center">
  <img src="https://www.olivetin.app/images/logo.svg" alt="OliveTin" width="300"/>
</p>
<h3 align="center">Safe and simple access to predefined shell commands from a web interface</h3>


# Ansible Role - OliveTin

Installs [OliveTin](https://www.olivetin.app), a web page of buttons that run predefined shell commands, from the official release package or Docker image.

## Default accounts

| User | Password | Can do |
|---|---|---|
| `admin` | `$OLIVETIN_ADMIN_PASSWORD`, else `admin` | Run every action, including restarting services |
| `guest` | `guest` | Look only |

**Change these before the page is reachable by anyone else.** Set the admin password in the environment, or define your own accounts, which replaces both:

```yaml
olivetin_users:
  - username: alice
    usergroup: admins
    password: "{{ lookup('env', 'ALICE_PASSWORD') }}"
  - username: guest
    usergroup: guests
    password: guest
```

On the command line, pass them as JSON:

```bash
ansible-playbook play.yml -e '{"olivetin_users": [{"username": "admin", "usergroup": "admins", "password": "mysecret"}]}'
```

Passwords are stored as Argon2id hashes, made on the target.

## Requirements

- Ansible 2.16 or newer, with `community.docker` for Docker installs (installed with this collection)
- `become: true`
- systemd on the target

Tested on Fedora 45, Debian 12 and 13, Ubuntu 24.04 and 26.04, and Rocky Linux 9 and 10. On Rocky, Alma and CentOS the role enables EPEL for the password library; on RHEL, enable EPEL first.

## Quick start

```yaml
- name: Install OliveTin
  hosts: servers
  become: true
  roles:
    - role: brcak_zmaj.almir_ansible.olivetin
```

Then open `http://<host>:1337`. The role does not open firewall ports or set up TLS; put a reverse proxy in front for anything beyond a trusted network.

`olivetin_version: latest` (the default) upgrades on each run. Pin a release tag such as `"3000.24.1"` to stay put.

## Docker

```yaml
- name: Install OliveTin with Docker
  hosts: servers
  become: true
  roles:
    - role: brcak_zmaj.almir_ansible.olivetin
      vars:
        olivetin_install_method: docker
```

The role installs Docker from the distribution if it is missing. RHEL and its clones do not package it, so [install Docker CE](https://docs.docker.com/engine/install/) there first.

By default the container runs as root **with the Docker socket mounted**, which is full control of the host. Set `olivetin_docker_mount_socket: false` if your actions don't manage Docker.

## Variables

| Variable | Default | Purpose |
|---|---|---|
| `olivetin_install_method` | `package` | `package` or `docker` |
| `olivetin_version` | `latest` | Package release tag |
| `olivetin_docker_version` | `latest` | Image tag |
| `olivetin_port` | `1337` | Web port (package) |
| `olivetin_docker_port` | `1337` | Web port (Docker) |
| `olivetin_config_path` | empty | Your own config file on the target, installed instead of the role's template. Add `include: config.d` to it if you use that |
| `olivetin_config_d_enabled` | `true` | Also load `config.d/` |
| `olivetin_uninstall` | `false` | Remove OliveTin, its config and the Semaphore units. Docker, its network and helper packages stay |

The config is at `/etc/OliveTin/config.yaml`, or `/docker/OliveTin/config.yaml` for Docker. Access rules and the rest are in [`defaults/main.yml`](defaults/main.yml). The package installs a service named `OliveTin` (capital O and T).

## Adding your own actions

Put YAML files with an `actions:` list in `config.d/`, next to the config, then restart OliveTin (`sudo systemctl restart OliveTin`, or restart the container). Their actions are added to the existing ones. Keep other keys in the main config: the last file read wins. See [includes](https://docs.olivetin.app/reference/includes.html).

## Semaphore integration (optional)

Makes one button for each task template of a [Semaphore](https://semaphoreui.com) project. A systemd timer on the host refreshes the list; new buttons appear without a restart.

```yaml
- name: OliveTin with Semaphore buttons
  hosts: servers
  become: true
  roles:
    - role: brcak_zmaj.almir_ansible.olivetin
      vars:
        olivetin_semaphore_integration_enabled: true
        olivetin_semaphore_url: "http://semaphore.example.com:3000"
        olivetin_semaphore_api_token: "{{ lookup('env', 'SEMAPHORE_API_TOKEN') }}"
        olivetin_semaphore_project_id: "1"
        olivetin_semaphore_blocklist_ids: [12, 34]
```

**Every template not in the blocklist becomes a button**, so check the project for destructive ones first.

| Variable | Default | Purpose |
|---|---|---|
| `olivetin_semaphore_url` | empty | Base URL, no trailing slash (required) |
| `olivetin_semaphore_api_token` | empty | API token from the Semaphore user menu (required) |
| `olivetin_semaphore_project_id` | empty | Project to read (required) |
| `olivetin_semaphore_blocklist_ids` | `[]` | Template IDs to leave out |
| `olivetin_semaphore_action_acl` | `["admins"]` | Access lists added to each button |
| `olivetin_semaphore_action_confirm` | `true` | Ask before running |
| `olivetin_semaphore_scraper_interval` | `5min` | How often to refresh |

To refresh now: `sudo systemctl start olivetin-semaphore-scraper.service`.

Setting `olivetin_semaphore_integration_enabled` back to `false` does not remove what was installed. Stop it with `sudo systemctl disable --now olivetin-semaphore-scraper.timer` and delete `config.d/50-semaphore-actions.yaml`, or uninstall the role.

**Where the token is kept:**

- **Package installs, systemd 250 or newer:** encrypted with `systemd-creds` and handed only to OliveTin and the scraper.
- **Docker, or older systemd:** a root-only file. With Docker the token is also a container environment variable, visible through `docker inspect`.

It is never written into the buttons' config file.

## References

- [OliveTin Official Documentation](https://docs.olivetin.app/)
- [OliveTin GitHub Repository](https://github.com/OliveTin/OliveTin)
- [Fedora Installation Guide](https://docs.olivetin.app/install/linux_fedora.html)
- [Debian Installation Guide](https://docs.olivetin.app/install/linux_deb.html)
- [Docker Compose Guide](https://docs.olivetin.app/install/docker_compose.html)
- [Config Includes (config.d)](https://docs.olivetin.app/reference/includes.html)
- [Local User Authentication](https://docs.olivetin.app/security/local.html)
- [Semaphore UI](https://semaphoreui.com) / [Semaphore API](https://docs.semui.co/administration-guide/api)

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
