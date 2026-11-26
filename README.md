# ~/nimscodes

`LINUX` · `VIRTUALIZATION` · `AUTOMATION`

I’m turning my workstation into a personal DevSecOps homelab. I’m documenting each build as I go, from getting the first VM online to making the setup repeatable with Ansible.

```text
$ lab status
Host     Ubuntu on Ryzen 9 · 64 GB RAM
KVM      AMD-V enabled · /dev/kvm present
Up next  Boot the first VM and connect over SSH
```

## Homelab build log

| Milestone | What I’m testing |
| :--- | :--- |
| **Workstation → lab host** | Boot Ubuntu and verify that the host exposes KVM. |
| **First Linux VM** | Boot a guest, connect over SSH, and check its resource usage. |
| **Repeatable setup** | Use Ansible to configure a fresh VM from scratch. |
| **First deployment** | Run a containerized app and automate its deployment. |

[Explore the homelab repository](https://github.com/nimscodes/homelab-infrastructure)
