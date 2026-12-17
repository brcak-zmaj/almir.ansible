# Ansible role: proxmox_snapshot

Takes, rolls back, deletes and lists snapshots of Proxmox VE virtual machines
and containers. It exposes what Proxmox offers: a description, the memory of a
running VM, forced removal, and starting a guest after a rollback.

The role carries out actions on the node it runs on. Taking a snapshot changes
nothing when one of that name exists; a rollback happens each time it runs.

## Requirements

A Proxmox VE node (Debian 12 or 13). The role works as root with the guests of
the node it runs on. In a cluster, run it on the node that holds the guest: a
guest on another node is refused with a message that names the node.

## Undo a change that went wrong

Snapshot first, change, roll back in `rescue`, and drop the snapshot in
`always` so it does not linger (a snapshot left behind slows the guest's disk
and holds storage). The entries are set once for the play, so every step names
the same guests and snapshot.

```yaml
- hosts: pve1
  become: true
  vars:
    proxmox_snapshot_guests:
      - vmid: 200
        name: before-upgrade
        description: Before the 2026-12 patch run
        vmstate: true             # the running VM, memory included
  tasks:
    - name: Snapshot before the change
      ansible.builtin.include_role:
        name: brcak_zmaj.almir_ansible.proxmox_snapshot

    - name: Change the guest
      block:
        - name: Run the upgrade
          ansible.builtin.include_tasks: upgrade.yml
      rescue:
        - name: Put the guests back
          ansible.builtin.include_role:
            name: brcak_zmaj.almir_ansible.proxmox_snapshot
            tasks_from: rollback

        - name: Report the failure
          ansible.builtin.fail:
            msg: The upgrade failed and the guests were rolled back.
      always:
        - name: Drop the snapshot
          ansible.builtin.include_role:
            name: brcak_zmaj.almir_ansible.proxmox_snapshot
            tasks_from: delete
```

## Task files

| `tasks_from` | Does |
|---|---|
| `main` (default) | Takes the snapshots. An existing one is kept; its description is updated when it differs |
| `rollback` | Rolls each guest back to the named snapshot |
| `delete` | Deletes the snapshots; one that does not exist is not an error |
| `list` | Prints the snapshots of the guests on the node and sets the fact `proxmox_snapshot_list` |

All but `list` act on `proxmox_snapshot_guests`.

## Snapshot entries

`vmid` and `name` are required. `name` follows Proxmox: a letter, then letters,
digits, `_` or `-`, 2 to 40 characters in all.

| Key | Default | Description |
|---|---|---|
| `description` | | Text stored with the snapshot |
| `vmstate` | `proxmox_snapshot_vmstate` (`false`) | Take: VMs only. Save the memory too, so a rollback resumes the running VM. Setting it for a container is an error |
| `replace` | `proxmox_snapshot_replace` (`false`) | Take: delete a snapshot of that name and take it again |
| `start` | `proxmox_snapshot_start` (`false`) | Rollback: start the guest afterwards. A VM whose snapshot has memory starts anyway |
| `sync_time` | the guest agent setting | Rollback, VMs only: set the guest clock after the memory is restored |
| `force` | `proxmox_snapshot_force` (`false`) | Delete: remove the snapshot from the configuration even when removing its disk snapshots fails |

## Listing

```yaml
- ansible.builtin.include_role:
    name: brcak_zmaj.almir_ansible.proxmox_snapshot
    tasks_from: list
  vars:
    proxmox_snapshot_list_vmids: [200]    # empty: every guest on the node
```

`proxmox_snapshot_list` is set afresh on each run and holds one entry per
snapshot, oldest first within a guest: `vmid`, `name`, `description`,
`snaptime`, `vmstate` and `parent`.

## What the role checks

Before it changes any guest, the role checks every entry: a guest that does not
exist or is on another node, a snapshot name Proxmox would refuse, an unknown
key, memory requested for a container, and for a rollback a snapshot that does
not exist. One wrong entry stops the request with nothing changed, also with
`--check`, which validates and takes no action.

## What Proxmox decides

The role does not second-guess Proxmox, and its messages reach the play:
- A rollback follows the rules of the guest's storage. On ZFS, a guest rolls
  back only to its newest snapshot, or the newer ones must be deleted first.
- A VM with a memory snapshot starts after its rollback; one without stays as
  its snapshot left it unless `start` is set.
- A stopped VM has no memory to save: `vmstate` is accepted and the snapshot is
  taken without it.
- Storage without snapshot support, a template, or a guest locked by a backup
  refuses the snapshot, with the reason in the failed task.
- Right after a memory rollback a guest can stay locked for a while on slow
  storage. The role retries an action that fails only because of that lock, up
  to six times, ten seconds apart; any other failure stops at once.
- A refusal is a failed task with Proxmox's reason in `stderr`, which a
  `rescue` can read as `ansible_failed_result.stderr`.

## Tags

`proxmox_snapshot` selects the role's tasks.

## License

GPL-3.0-or-later
