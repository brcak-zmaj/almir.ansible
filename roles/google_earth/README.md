## Ansible role - Google Earth

Installs Google Earth Pro from Google's official package. The package adds
Google's apt repository, so normal system upgrades keep it current.

## Requirements

- Debian or Ubuntu on x86_64
- Run with `become: true`

## Role Variables

| Variable Name | Description | Default Value |
|---|---|---|
| `google_earth_package_url` | Package to install when Google Earth is missing | `https://dl.google.com/linux/direct/google-earth-pro-stable_current_amd64.deb` |

## Dependencies

No Dependencies


## Installation

This role is part of the `brcak_zmaj.almir_ansible` collection. Install the collection:

```bash
ansible-galaxy collection install brcak_zmaj.almir_ansible
```
## Playbook

```yaml
- name: Install Google Earth
  hosts: all
  become: true
  roles:
    - role: brcak_zmaj.almir_ansible.google_earth
```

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
