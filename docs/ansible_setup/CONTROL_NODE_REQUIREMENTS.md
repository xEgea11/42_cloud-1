# Ansible Control Node Requirements

## 1. Purpose

This document defines the requirements for a machine to be used as
the Ansible control node for the Cloud-1 project.

The control node is responsible for executing Ansible playbooks and
managing the target infrastructure remotely.

The control node may be a virtual machine, physical machine, cloud
instance, or other compatible Linux environment.

## 2. Operating System

The control node must run a supported Linux distribution.

Current development environment:

- Ubuntu 22.04 LTS

The operating system must provide:

- Python 3
- SSH client
- Package manager
- Network connectivity to the managed nodes

## 3. Required Software

The following software must be installed on the control node:

| Software | Requirement | Purpose |
|---|---|---|
| Python 3 | Required | Ansible runtime |
| Ansible | Required | Infrastructure automation |
| OpenSSH Client | Required | Communication with managed nodes |
| Git | Required | Repository management |

## 4. Installation

Update package information

```bash
sudo apt update
```
Install required system packages

```bash
sudo apt install -y python3 python3-pip python3-venv pipx openssh-client git
```

Ensure pipx is available in the PATH

```bash
pipx ensurepath
```

Install Ansible

```
pipx install ansible-core==2.17.14
```

## 5. Verification

Verify the installation with:

```bash
ansible --version
python3 --version
ssh -V
git --version
```
The control node must expose the following Ansible commands:

- `ansible`
- `ansible-playbook`
- `ansible-galaxy`
- `ansible-vault`

All commands must report Ansible Core version `2.17.14`.


Why these packages?

| Package          | Why we install it                               |
| ---------------- | ----------------------------------------------- |
| `python3`        | Ansible's runtime                               |
| `python3-pip`    | Python package management                       |
| `python3-venv`   | Python virtual environments                     |
| `pipx`           | Isolated installation of Ansible                |
| `openssh-client` | SSH connections to managed nodes                |
| `git`            | Access and management of the project repository |
| `ansible`        | Infrastructure automation                       |


## 6. Network Requirements

The control node must have:

Network connectivity to the managed nodes.
DNS resolution when required.
Outbound connectivity to download required packages and dependencies.

The specific network implementation is environment-dependent.

For example, the control node may communicate with managed nodes
through a private network, VPN, cloud virtual network, or local
network.

The control node must not depend on a specific virtualization
technology.



