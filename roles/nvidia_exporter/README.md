# Ansible role: nvidia_exporter

GPU metrics for Prometheus with
[nvidia_gpu_exporter](https://github.com/utkuozdemir/nvidia_gpu_exporter),
installed from its official `.deb` or `.rpm` package and verified by checksum.
The NVIDIA driver must already work on the host.

## Example

```yaml
- hosts: gpu_hosts
  become: true
  roles:
    - role: brcak_zmaj.almir_ansible.nvidia_exporter
      vars:
        nvidia_exporter_listen_address: "192.0.2.10:9835"
```

## Variables

| Variable | Default | Description |
|---|---|---|
| `nvidia_exporter_version` | `latest` | A release such as `2.2.0`, or `latest` |
| `nvidia_exporter_listen_address` | `:9835` | Address and port of `/metrics` |
| `nvidia_exporter_extra_args` | `""` | More command line flags |

With `latest`, a new upstream release is installed on the next run.

The metrics have no authentication. Limit access to your Prometheus server with
a firewall, or set the listen address to a private interface.

## Prometheus and Grafana

```yaml
scrape_configs:
  - job_name: nvidia_gpu
    static_configs:
      - targets: ["gpu-host:9835"]
```

Grafana dashboard: [14574](https://grafana.com/grafana/dashboards/14574).

## Upgrading from the earlier role

The `gpu_exporter_*` and `nvidia_gpu_exporter_*` variables are gone. A host set
up by the earlier role is upgraded in place.

## Requirements

Debian 12 or newer, Ubuntu 22.04 or newer, RHEL family 9 or newer, or Fedora,
on x86_64 or aarch64, with systemd.

## Tags

`nvidia_exporter`.
