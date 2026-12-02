<p align="center">
<img src="https://i.imgur.com/m0AfMLb.png" alt="Wazuh logo"/>
</p>

# Wazuh SIEM Lab on Microsoft Azure

A three-part lab that builds a working Wazuh SIEM in Azure, from an empty subscription to a live dashboard receiving alerts from a monitored Windows endpoint.

Built against the official Wazuh documentation (version 4.14.x, installation assistant method). This is an original lab write-up, not a copy of any other author's repository.

## Portfolio Project

**Author:** Anthony Maleke

**Contact:** [Linkedin](https://www.linkedin.com/in/anthonymaleke/)

## Video walkthrough

[Youtube: Install Wazuh from Scratch](https://youtu.be/Sv7vw-rw3vo)

## Lab architecture

```
                         Internet
                             |
                  (NSG: only my public IP)
                    22/tcp SSH   443/tcp HTTPS
                             |
        +--------------------v---------------------+
        |   Azure VNet 10.0.0.0/16  (snet-lab)     |
        |                                          |
        |  +----------------+    +--------------+  |
        |  | vm-wazuh-server|<---| vm-win-agent |  |
        |  | Ubuntu 24.04   |    | Windows      |  |
        |  | indexer        |    | Server 2022  |  |
        |  | server         |    | Wazuh agent  |  |
        |  | dashboard      |    +--------------+  |
        |  +----------------+   1514/1515 inside   |
        |                       the VNet only      |
        +------------------------------------------+
```

## Repositories

Each part lives in its own repository and its README is self-contained.

| Part | Repository | What it covers |
| ---- | ---------- | -------------- |
| 1 | [wazuh-azure-prereqs](https://github.com/anthonymaleke/wazuh-azure-prereqs) | Resource group, network, firewall rules, Ubuntu VM, SSH access, cost controls |
| 2 | [wazuh-install](https://github.com/anthonymaleke/wazuh-install) | Wazuh installation assistant, credentials, dashboard login, service checks |
| 3 | [wazuh-agent-detection](https://github.com/anthonymaleke/wazuh-agent-detection) | Windows VM, agent install and enrollment, failed-logon and file integrity detections |

## Requirements

- An Azure subscription (a free account works, see the cost note)
- A terminal with an SSH client
- Optional: Azure CLI (`az`)

## Cost note

A free Azure account is limited to 4 vCPUs in total per region. The Wazuh server VM is sized at 2 vCPU and 8 GiB RAM and the Windows agent VM at 2 vCPU, which together fit that limit. Wazuh recommends 4 vCPU and 8 GiB RAM for up to 25 agents, so this is a lab-scale deployment. Deallocate the VMs when idle, use auto-shutdown, and delete the resource group when finished.

## Security notes

- Every inbound Azure firewall rule is restricted to a single public IP.
- Credentials, certificates, and SSH keys are never committed to these repositories.

## Official references

- Installation guide: https://documentation.wazuh.com/current/installation-guide/index.html
- Quickstart: https://documentation.wazuh.com/current/quickstart.html
- Proof of concept guides: https://documentation.wazuh.com/current/proof-of-concept-guide/index.html
