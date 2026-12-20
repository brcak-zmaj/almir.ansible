# Changelog

## 2.1.1

- `netdata` installs again: the outdated installer checksum is gone, and the
  installer now receives its arguments on ansible-core 2.19 and later.
- `mysql_tuning` and `postgresql_tuning`: the user limits now take effect, for
  logins and for the database service. Kernel settings are written to
  `/etc/sysctl.d` only, and the shared memory sizes can be overridden.
- `google_earth` installs Google's official package.
- `nut` client mode works on the RHEL family.
- `astral_uv` works on EL, and `mullvad_browser` on a minimal Debian.
- `my_pc_setup`: fixed tasks that fail on current Ansible.
- Role variables carry the role name as a prefix; see each role's defaults.
- Every push is checked with ansible-lint and Molecule.
