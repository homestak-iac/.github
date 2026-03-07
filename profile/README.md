### Infrastructure-as-code engine for homestak

Orchestration, provisioning, configuration, and image building for [homestak](https://github.com/homestak-dev) homelabs.

```bash
curl -fsSL https://raw.githubusercontent.com/homestak-dev/bootstrap/master/install.sh | bash
```

[![Proxmox](https://img.shields.io/badge/Proxmox-E57000?logo=proxmox&logoColor=white)](https://www.proxmox.com/)
[![Debian](https://img.shields.io/badge/Debian-A81D33?logo=debian&logoColor=white)](https://www.debian.org/)
[![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white)](https://www.ansible.com/)
[![OpenTofu](https://img.shields.io/badge/OpenTofu-813cf3?logo=opentofu&logoColor=white)](https://opentofu.org/)
[![Packer](https://img.shields.io/badge/Packer-02A8EF?logo=packer&logoColor=white)](https://www.packer.io/)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue)](LICENSE)

---

### Repositories

| Repo | Purpose |
|------|---------|
| **[iac-driver](https://github.com/homestak-iac/iac-driver)** | Orchestration engine — manifest-driven node lifecycle |
| **[ansible](https://github.com/homestak-iac/ansible)** | Playbooks for PVE host and VM configuration |
| **[tofu](https://github.com/homestak-iac/tofu)** | OpenTofu modules for VM provisioning |
| **[packer](https://github.com/homestak-iac/packer)** | Custom Debian cloud images |

---

### Part of the homestak ecosystem

| Org | Purpose |
|-----|---------|
| **[homestak-dev](https://github.com/homestak-dev)** | Platform development and process |
| **homestak-iac** | Infrastructure-as-code engine (you are here) |
| **[homestak-apps](https://github.com/homestak-apps)** | Application deployment |

---

Apache 2.0
