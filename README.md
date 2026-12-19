# TFM FOREMAN

One tool to deploy the stack

      +---------------------+
      |      App (code)     |
    ~~+---------------------+~~
      |  Operating System   |
      +---------------------+
      |      (Virtual)      |
    ~~+---------------------+~~
      |      Physical       |
      +---------------------+

An Ansible automation suite to **deploy and provision a full [Foreman](https://www.foreman.com) instance**
(server provisioning platform: PXE / TFTP / DHCP / DNS, host management, Puppet integration),
from bare OpenStack virtual machines to a fully configured, production-ready platform.

The stack is split into **separate Git repositories imported as submodules** under `roles/`,
so each component can be versioned, reused and updated independently.

> 🇫🇷 French version: [README_FR.md](README_FR.md)

---

## Table of Contents

- [Architecture](#architecture)
- [Repository layout](#repository-layout)
- [Principles & key concepts](#principles--key-concepts)
- [Getting started](#getting-started)
- [Typical deployment flow](#typical-deployment-flow)
- [Common tasks](#common-tasks)
- [Supporting services](#supporting-services)
- [Secrets management](#secrets-management)
- [Requirements](#requirements)
- [Troubleshooting](#troubleshooting)
- [Playbook graphs](#playbook-graphs)
- [Useful links](#useful-links)

---

## Architecture

Foreman is deployed as a **4-tier stack**, each tier being a dedicated host:

| Layer | Role | Responsibility |
|-------|------|----------------|
| `foreman-app` | Foreman web application | Rails/Ruby application server, UI + API, DB migrations/seeds |
| `foreman-db` | PostgreSQL | Dedicated database server for the Foreman application |
| `foreman-puppet` | Puppetserver | Puppet CA, autosign, agent SSL bootstrap |
| `foreman-proxy` | Smart Proxy | TFTP / DHCP / DNS provisioning proxy, plugins (Salt, Bind, monitoring) |

Then a **provisioning step** (`foreman-custom`) configures everything through the Foreman API.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        deploy_foreman.yml                                   │
│                                                                             │
│  1. foreman_puppet.yml        →  Puppetserver + CA (roles/foreman-puppet)   │
│  2. foreman_db.yml            →  PostgreSQL  (roles/foreman-db)             │
│  3. foreman_app.yml           →  Foreman App (roles/foreman-app)            │
│  4. foreman_proxy.yml         →  Smart Proxy (roles/foreman-proxy)          │
│  5. foreman_provisioning.yml  →  API config (roles/foreman-custom)          │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Repository layout

```
.
├── playbooks/
│   ├── deploy_foreman.yml          # End-to-end deployment entry point
│   ├── create_instance.yml         # Create OpenStack VMs (cloud-init)
│   ├── deploy_dns.yml              # BIND servers
│   ├── deploy_ldap.yml             # OpenLDAP servers
│   ├── deploy_monitoring.yml       # Icinga2 stack (db/web/app/sat)
│   ├── deploy_guacamole.yml        # Guacamole remote access
│   ├── upgrade.yml                 # APT upgrade + reboot if required
│   ├── foreman/                    # One playbook per stack layer + provisioning
│   └── monitoring/                 # Icinga2 server & agent playbooks
├── roles/                          # Git submodules
│   ├── foreman-app/                # Foreman application role
│   ├── foreman-db/                 # PostgreSQL role
│   ├── foreman-puppet/             # Puppetserver role
│   ├── foreman-proxy/              # Smart Proxy role
│   └── foreman-custom/             # Foreman API provisioning role
├── inventory/
│   ├── opn/ lab5/ mgmt/            # Environment-specific inventories
│   ├── foreman.yaml                # Dynamic inventory (Foreman plugin)
│   ├── openstack.yaml              # Dynamic inventory (OpenStack)
│   └── vault                       # Shared encrypted secrets
├── files/                          # Templates, CAs, schemas, SVG diagrams
├── run_prov.sh                     # Full deploy + provisioning entrypoint
├── run_update.sh                   # Git + submodules update entrypoint
├── generatesvg.sh                  # Generate Ansible grapher SVGs
├── ansible.cfg                     # Global Ansible configuration
└── requirements.yml                # Collections & Galaxy roles
```

## Principles & key concepts

- **Modular roles as submodules** — each stack layer lives in its own Git repository
  (`foreman-app`, `foreman-db`, `foreman-puppet`, `foreman-proxy`, `foreman-custom`),
  imported under `roles/` via `.gitmodules`.
- **OS-specific logic** — every role includes `vars/{{ ansible_os_family }}.yml` and
  `Setup_{{ ansible_os_family }}.yml` (Debian, RedHat, ...). The targeted environment is
  **Debian 12**.
- **Foreman installer driven by variables** — `foreman-installer` options are built from
  variables (`Setup_Options.yml`) so plugins, compute providers and ini-style options can
  be enabled declaratively.
- **Provisioning through the Foreman API** — `foreman-custom` uses the `theforeman.foreman`
  collection (delegated to localhost) to configure organizations, locations, domains,
  subnets, auth sources (LDAP), compute resources (OpenStack), OSes, provisioning templates,
  host groups, roles and user groups.
- **OpenStack as infrastructure provider** — VMs are created upfront (`create_instance.yml`,
  `openstack.cloud.server`, cloud-init) and mapped to inventory groups (`tfm_app`,
  `tfm_db`, `tfm_proxy`, `tfm_puppet`).
- **Lifecycle** — bootstrap (new VMs) → deploy (stack) → provisioning (Foreman objects),
  each step isolated by Ansible tags.

## Getting started

### Prerequisites

- Debian 12 control host (Python 3, pip, virtualenv)
- SSH access to the target infrastructure
- OpenStack credentials for VM creation (`openstack` CLI / clouds.yaml)
- Vault password file (`ansible.cfg` → `vault_password_file = .vaultpass`)

### Installation

```bash
# 1. Clone with submodules
git clone --recurse-submodules --shallow-submodules <repo>
cd ansible-foreman
git submodule update --init --recursive

# 2. Python virtualenv
apt-get -qy install python3 python3-pip virtualenv
virtualenv -p python3 .venv
.venv/bin/pip3 install -r requirements.txt
# psycopg2 requires libpq-dev for "pg_config"

# 3. Collections & roles
export ANSIBLE_COLLECTIONS_PATH=./collections
ansible-galaxy collection install -r roles/requirements.yml
export ANSIBLE_ROLES_PATH=./roles
ansible-galaxy role install -r roles/requirements.yml

# 4. Sanity check: no missing submodules
git submodule status | grep '^-' && echo "Missing submodules!" || echo "OK"
```

### Typical deployment flow

```bash
source .venv/bin/activate

# 1. Create the OpenStack instances (inventory groups tfm_*)
.venv/bin/ansible-playbook -i inventory/opn playbooks/create_instance.yml --limit tfm

# 2. Deploy the whole Foreman stack
.venv/bin/ansible-playbook -i inventory/opn playbooks/deploy_foreman.yml

# 3. Provision Foreman objects (organizations, host groups, templates, ...)
.venv/bin/ansible-playbook -i inventory/opn playbooks/deploy_foreman.yml --tags provisioning
```

Or use the provided wrapper:

```bash
./run_prov.sh     # git pull + submodule update + create instances + deploy + provisioning
./run_update.sh   # git pull + submodule update --init --recursive --remote
```

### Deploy individual layers

```bash
ansible-playbook -i inventory/opn playbooks/foreman/foreman_puppet.yml --tags puppet
ansible-playbook -i inventory/opn playbooks/foreman/foreman_db.yml     --tags db
ansible-playbook -i inventory/opn playbooks/foreman/foreman_app.yml    --tags app
ansible-playbook -i inventory/opn playbooks/foreman/foreman_proxy.yml  --tags proxy,oauth

# + fixdhcp for Debian >10 with broken OMAPI in isc-dhcp packaging
ansible-playbook -i inventory/opn playbooks/foreman/foreman_proxy.yml  --tags proxy,oauth,fixdhcp
```

> **Note**: the inventory name `opn` is an example — the same flow applies to `lab5`, `mgmt`, etc.

## Common tasks

| Goal | Command |
|------|---------|
| Full deploy + provisioning | `./run_prov.sh` |
| Upgrade (APT + reboot if needed) | `ansible-playbook -i inventory/opn playbooks/upgrade.yml` |
| Deploy monitoring agents | `ansible-playbook -i inventory/opn playbooks/monitoring/monitoring_agent.yml` |
| Create a host in Foreman (OpenStack) | `playbooks/create_hosts_openstack.sh` |
| Create a host in Foreman (VMware) | `ansible-playbook playbooks/create_hosts_vmware.yml` |
| Generate playbook graphs | `./generatesvg.sh` |

## Supporting services

- **DNS** — `deploy_dns.yml` (BIND via `ansible-role-bind`)
- **LDAP** — `deploy_ldap.yml` (OpenLDAP via `ansible-openldap`, schemas under `files/openldap/`)
- **Monitoring** — Icinga2 (`icinga.icinga` collection): dedicated `monitoring_{db,web,app,sat}`
  servers plus agents deployed on every host (`monitoring_agent.yml`)
- **Remote access** — Guacamole (`deploy_guacamole.yml`)
- **SSO/Keycloak** — optional integration (reverse-proxy example in `files/apache2_proxy_sso.conf`)

## Secrets management

- **Ansible Vault** is used throughout: `vault_password_file = .vaultpass` (`ansible.cfg`),
  dedicated `vault` files in every `group_vars` (all, tfm, monitoring, ldapservers, dns),
  and inline `!vault` strings (e.g. OpenStack compute resource passwords).
- Reference commands: `files/ANSIBLE_VAULT.md`.
- **Never commit plain-text credentials** — always use Ansible Vault, environment variables
  or a dedicated secret store.

## Requirements

See `requirements.txt` (Ansible, ansible-lint, psycopg2, dnspython, passlib, openstacksdk)
and `requirements.yml` for the collections and Galaxy roles:

- Collections: `community.general`, `community.postgresql`, `community.mysql`,
  `community.crypto`, `devsec.hardening`, `theforeman.foreman`, `theforeman.operations`,
  `openstack.cloud`, `icinga.icinga`, `middleware_automation.keycloak`
- Roles: `geerlingguy.mysql`, `geerlingguy.apache`, `bertvv/ansible-role-bind`,
  `robertdebock/ansible-role-grub`, `criecm/ansible-role-openldap`,
  `ajanis/ansible-openldap`, `gcoop-libre/ansible-role-deploy-git-repos`

## Troubleshooting

- **Connection issues** → verify SSH keys, network/VPN access and that the OpenStack
  instances exist (`openstack server list`).
- **Missing secrets** → ensure the vault password file exists and that all `vault` files
  are present in `group_vars`.
- **Submodule errors** → `./run_update.sh` or
  `git submodule update --init --recursive --remote`.
- **psycopg2 build failure** → install `libpq-dev` on the control host.
- **Icinga2 zones not joining** → check the agent playbook variables
  (`icinga2_constants.TicketSalt`, `groups['monitoring_app']`) and `.icinga-server-ticketsalt`.
- **Dry run** → always validate with `ansible-playbook --check` before destructive changes.

## Playbook graphs

Generated with `ansible-playbook-grapher` (see `generatesvg.sh`):

    ansible-playbook-grapher -vvvvvv --include-role-tasks -i inventory/mgmt playbooks/foreman_db.yml

<img src="files/foreman_db.svg" alt="foreman_db svg" width="1200"/><br>

    ansible-playbook-grapher -vvvvvv --include-role-tasks -i inventory/mgmt playbooks/foreman_puppet.yml

<img src="files/foreman_puppet.svg" alt="foreman_puppet svg" width="1200"/><br>

    ansible-playbook-grapher -vvvvvv --include-role-tasks -i inventory/mgmt playbooks/foreman_app.yml

<img src="files/foreman_app.svg" alt="foreman_app svg" width="1200"/><br>

    ansible-playbook-grapher -vvvvvv --include-role-tasks -i inventory/mgmt playbooks/foreman_proxy.yml --tags fixdhcp

<img src="files/foreman_proxy.svg" alt="foreman_proxy svg" width="1200"/><br>

    ansible-playbook-grapher -vvvvvv --include-role-tasks -i inventory/mgmt playbooks/foreman_provisioning.yml --tags provisioning

<img src="files/foreman_provisioning.svg" alt="foreman_provisioning svg" width="1200"/><br>

    ansible-playbook-grapher -vvvvvv --include-role-tasks -i inventory/mgmt playbooks/foreman_deploy.yml --tags tfm,fixdhcp,provisioning

<img src="files/foreman_deploy.svg" alt="foreman_deploy svg" width="1200"/><br>

## Useful links

- [Foreman documentation](https://www.foreman.com)
- [Ansible documentation](https://docs.ansible.com)
- [INSTALL.md](INSTALL.md)
- [README_FR.md](README_FR.md)

## License / notes

This project is an internal automation suite. Some tasks deliberately rely on
`ansible.builtin.shell` (Foreman installer, `foreman-rake` migrations, SSL bootstraps);
always review the tasks before running them against production environments.
