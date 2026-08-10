# Ansible Role: proxmox-lxc

[![CI](https://github.com/xxthunder/ansible-role-proxmox-lxc/actions/workflows/test.yml/badge.svg)](https://github.com/xxthunder/ansible-role-proxmox-lxc/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Ansible](https://img.shields.io/badge/Ansible-2.11%2B-blue.svg)](https://docs.ansible.com/)
[![ansible-lint](https://img.shields.io/badge/ansible--lint-passing-brightgreen.svg)](https://ansible.readthedocs.io/projects/lint/)

Idempotently provision a [Proxmox VE](https://www.proxmox.com/) LXC container
with `pct`, driven entirely over SSH. The role:

- Creates the container from an existing OS template (skips if the CTID exists).
- Applies optional **bind mounts** (`pct set -mpN`), idempotent on the
  host→container pair.
- Applies optional **device passthrough** (`pct set -devN`, PVE 8.2+) — e.g. a
  USB serial coordinator by its stable `/dev/serial/by-id/...` path — idempotent
  on the device path.
- Starts the container and *(optionally)* seeds `authorized_keys` so a follow-up
  play can reach it over SSH.

### Why `pct` over SSH, not the Proxmox API?

A non-root API token hits the `Storage.pm` *"Only root can pass arbitrary
filesystem paths"* check the moment you attach a bind-mount or a device. Running
`pct` as **real root on the node** sidesteps that check entirely, so this role
drives `pct` directly rather than the API. The trade-off is its core
requirement: the controller must reach the PVE node as root over SSH.

## Requirements

- A **Proxmox VE node** (PVE 8/9, Debian bookworm/trixie) reachable as **root
  over SSH** — the role runs `pct` locally on the node.
- The target **OS template already present** on the node. Download it once:

  ```sh
  pveam update
  pveam download local debian-13-standard_13.0-1_amd64.tar.zst
  ```

- For device passthrough: PVE **8.2 or newer** (the `pct set -devN` syntax).

> **Check mode:** the `pct` tasks read and write live container state and have
> no useful `--check` preview, so they are skipped under `--check`. The
> argument-spec validation and the identity assert still run, so `--check` is a
> meaningful dry-run of the variable surface.

## Role Variables

### Required (no default)

| Variable | Type | Description |
|---|---|---|
| `proxmox_lxc_vmid` | int | Numeric container ID (CTID). |
| `proxmox_lxc_hostname` | str | Container hostname. |
| `proxmox_lxc_ostemplate` | str | Full pct template ref, e.g. `local:vztmpl/debian-13-standard_13.0-1_amd64.tar.zst`. Must already exist on the node. |

### Structural defaults (override only if needed)

Defined in `defaults/main.yml`; the values below are the defaults.

| Variable | Default | Description |
|---|---|---|
| `proxmox_lxc_cores` | `1` | vCPU cores. |
| `proxmox_lxc_memory_mb` | `512` | RAM in MiB. |
| `proxmox_lxc_swap_mb` | `512` | Swap in MiB. |
| `proxmox_lxc_disk_gb` | `8` | Rootfs size in GiB. |
| `proxmox_lxc_storage` | `local-lvm` | PVE storage for the rootfs. |
| `proxmox_lxc_bridge` | `vmbr0` | Bridge for eth0 (used to build the default `net0`). |
| `proxmox_lxc_net_ip` | `dhcp` | IP config for eth0 (e.g. `dhcp` or `10.0.0.5/24`). |
| `proxmox_lxc_mac` | `""` | Optional MAC for a stable DHCP lease. |
| `proxmox_lxc_net0` | _(computed)_ | Full pct `net0` string; override wholesale for static/VLAN setups. |
| `proxmox_lxc_nameserver` | `""` | Container resolver (pct `--nameserver`); empty = leave PVE's default. |
| `proxmox_lxc_searchdomain` | `""` | DNS search domain (pct `--searchdomain`); empty = leave PVE's default. |
| `proxmox_lxc_unprivileged` | `true` | Create the container unprivileged. |
| `proxmox_lxc_onboot` | `true` | Start automatically on node boot. |
| `proxmox_lxc_start` | `true` | Start after creating/configuring. |
| `proxmox_lxc_bind_mounts` | `[]` | Bind mounts (see below). |
| `proxmox_lxc_devices` | `[]` | Device passthrough (see below). |
| `proxmox_lxc_authorized_keys` | `[]` | Public keys to seed; empty = skip SSH seeding. |
| `proxmox_lxc_user` | `root` | Container user owning the seeded `authorized_keys`. |
| `proxmox_lxc_authorized_keys_path` | `/root/.ssh/authorized_keys` | On-disk authorized_keys path inside the container. |

**`proxmox_lxc_bind_mounts`** — list of `{ id, host, mount, options }`:

```yaml
proxmox_lxc_bind_mounts:
  - id: 0
    host: "/srv/data"
    mount: "/data"
    options: "ro=1,backup=0"   # optional extra pct mp attributes
```

**`proxmox_lxc_devices`** — list of `{ id, path, gid }`:

```yaml
proxmox_lxc_devices:
  - id: 0
    path: "/dev/serial/by-id/usb-Acme_Zigbee_Dongle-if00-port0"
    gid: 20                     # optional; expose under this group in the container
```

**Network reconciliation.** `net0`, `nameserver` and `searchdomain` are applied to
containers that *already exist*, not only at `pct create`, so changing them in
your vars and re-running is enough — no hand-run `pct set`. Three things to know:

- **A change restarts the container** (`pct reboot`, via the `Restart LXC`
  handler). PVE only rewrites the container's `/etc/hosts` and `resolv.conf` at
  start, so nothing else would make the new values take effect. Plan for the
  downtime on a container that serves something.
- **`net0` matching is additive.** Every attribute you set must be present on the
  container; attributes PVE adds on its own (`type=veth`) are ignored, as are
  ordering and MAC letter-case. Consequence: *removing* an attribute from
  `proxmox_lxc_net0` is not reconciled — set it to the value you want instead.
- **Empty `nameserver`/`searchdomain` mean "don't touch"**, which is the default
  and preserves PVE's own behaviour of copying the host's resolver into the
  container.

`meta/argument_specs.yml` is the authoritative, complete variable surface and is
validated at role start, so a missing or mistyped variable fails fast.

## Example Playbook

```yaml
- name: Provision an LXC on the PVE node
  hosts: pve_node            # reachable as root over SSH
  gather_facts: false
  roles:
    - role: proxmox-lxc
      vars:
        proxmox_lxc_vmid: 210
        proxmox_lxc_hostname: my-container
        proxmox_lxc_ostemplate: "local:vztmpl/debian-13-standard_13.0-1_amd64.tar.zst"
        proxmox_lxc_memory_mb: 1024
        proxmox_lxc_mac: "BC:24:11:AA:BB:CC"
        proxmox_lxc_devices:
          - id: 0
            path: "/dev/serial/by-id/usb-Acme_Zigbee_Dongle-if00-port0"
            gid: 20
        proxmox_lxc_authorized_keys:
          - "ssh-ed25519 AAAA... ansible@controller"
```

A typical two-play pattern provisions the container with this role, then
configures the service inside it with a second play once the container is in
inventory:

```yaml
- name: Provision
  hosts: pve_node
  roles:
    - role: proxmox-lxc
      vars: { ... }

- name: Configure the service inside
  hosts: my_container        # pinned IP, added to inventory after provisioning
  roles:
    - role: my-service-role
```

## Testing

The `default` molecule scenario is **syntax-check only** (`molecule syntax`):
provisioning a real LXC needs a Proxmox VE host and `pct`, which a containerised
CI runner cannot supply. End-to-end provisioning is verified manually against a
live PVE node — `--check`, then apply, then an idempotent re-run.

## License

MIT
