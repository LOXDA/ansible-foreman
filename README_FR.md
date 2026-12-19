# TFM FOREMAN

Un outil pour déployer le stack

      +---------------------+
      |      App (code)     |
    ~~+---------------------+~~
      |  Operating System   |
      +---------------------+
      |      (Virtual)      |
    ~~+---------------------+~~
      |      Physical       |
      +---------------------+

Une suite d'automatisation **Ansible** pour **déployer et provisionner une instance complète de [Foreman](https://www.foreman.com)**
(plateforme de provisioning de serveurs : PXE / TFTP / DHCP / DNS, gestion d'hôtes, intégration Puppet),
partant de machines virtuelles OpenStack vierges jusqu'à une plateforme entièrement configurée et prête pour la production.

Le stack est découpé en **dépôts Git séparés importés comme submodules** sous `roles/`,
afin que chaque composant puisse être versionné, réutilisé et mis à jour indépendamment.

> 🇬🇧 English version: [README.md](README.md)

---

## Table des matières

- [Architecture](#architecture)
- [Structure du dépôt](#structure-du-dépôt)
- [Principes & concepts clés](#principes--concepts-clés)
- [Pour commencer](#pour-commencer)
- [Flux de déploiement type](#flux-de-déploiement-type)
- [Tâches courantes](#tâches-courantes)
- [Services annexes](#services-annexes)
- [Gestion des secrets](#gestion-des-secrets)
- [Prérequis (requirements)](#prérequis-requirements)
- [Dépannage](#dépannage)
- [Graphes des playbooks](#graphes-des-playbooks)
- [Liens utiles](#liens-utiles)

---

## Architecture

Foreman est déployé sous forme d'un **stack en 4 couches**, chaque couche étant un hôte dédié :

| Couche | Rôle | Responsabilité |
|--------|------|----------------|
| `foreman-app` | Application web Foreman | Serveur applicatif Rails/Ruby, UI + API, migrations/seeds de la base |
| `foreman-db` | PostgreSQL | Serveur de base de données dédié à l'application Foreman |
| `foreman-puppet` | Puppetserver | CA Puppet, autosign, bootstrap SSL des agents |
| `foreman-proxy` | Smart Proxy | Proxy de provisioning TFTP / DHCP / DNS, plugins (Salt, Bind, monitoring) |

Puis une étape de **provisioning** (`foreman-custom`) configure l'ensemble via l'API Foreman.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        deploy_foreman.yml                                   │
│                                                                             │
│  1. foreman_puppet.yml        →  Puppetserver + CA (roles/foreman-puppet)   │
│  2. foreman_db.yml            →  PostgreSQL  (roles/foreman-db)             │
│  3. foreman_app.yml           →  Foreman App (roles/foreman-app)            │
│  4. foreman_proxy.yml         →  Smart Proxy (roles/foreman-proxy)          │
│  5. foreman_provisioning.yml  →  Config API (roles/foreman-custom)          │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Structure du dépôt

```
.
├── playbooks/
│   ├── deploy_foreman.yml          # Point d'entrée du déploiement complet
│   ├── create_instance.yml         # Création des VM OpenStack (cloud-init)
│   ├── deploy_dns.yml              # Serveurs BIND
│   ├── deploy_ldap.yml             # Serveurs OpenLDAP
│   ├── deploy_monitoring.yml       # Stack Icinga2 (db/web/app/sat)
│   ├── deploy_guacamole.yml        # Accès distant Guacamole
│   ├── upgrade.yml                 # Upgrade APT + reboot si nécessaire
│   ├── foreman/                    # Un playbook par couche du stack + provisioning
│   └── monitoring/                 # Playbooks serveurs & agents Icinga2
├── roles/                          # Submodules Git
│   ├── foreman-app/                # Rôle application Foreman
│   ├── foreman-db/                 # Rôle PostgreSQL
│   ├── foreman-puppet/             # Rôle Puppetserver
│   ├── foreman-proxy/              # Rôle Smart Proxy
│   └── foreman-custom/             # Rôle de provisioning via l'API Foreman
├── inventory/
│   ├── opn/ lab5/ mgmt/            # Inventaires par environnement
│   ├── foreman.yaml                # Inventaire dynamique (plugin Foreman)
│   ├── openstack.yaml              # Inventaire dynamique (OpenStack)
│   └── vault                       # Secrets chiffrés partagés
├── files/                          # Templates, CAs, schémas, diagrammes SVG
├── run_prov.sh                     # Script : déploiement + provisioning complet
├── run_update.sh                   # Script : mise à jour Git + submodules
├── generatesvg.sh                  # Génération des SVG ansible-playbook-grapher
├── ansible.cfg                     # Configuration globale Ansible
└── requirements.yml                # Collections & rôles Galaxy
```

## Principes & concepts clés

- **Rôles modulaires en submodules** — chaque couche du stack vit dans son propre dépôt Git
  (`foreman-app`, `foreman-db`, `foreman-puppet`, `foreman-proxy`, `foreman-custom`),
  importé sous `roles/` via `.gitmodules`.
- **Logique spécifique par OS** — chaque rôle inclut `vars/{{ ansible_os_family }}.yml` et
  `Setup_{{ ansible_os_family }}.yml` (Debian, RedHat, ...). L'environnement cible est
  **Debian 12**.
- **Installer Foreman piloté par variables** — les options de `foreman-installer` sont
  construites depuis des variables (`Setup_Options.yml`) afin d'activer déclarativement
  plugins, fournisseurs de compute et options de type ini.
- **Provisioning via l'API Foreman** — `foreman-custom` utilise la collection
  `theforeman.foreman` (déléguée à localhost) pour configurer organisations, locations,
  domaines, sous-réseaux, sources d'authentification (LDAP), compute resources (OpenStack),
  OS, templates de provisioning, host groups, rôles et groupes d'utilisateurs.
- **OpenStack comme fournisseur d'infrastructure** — les VM sont créées en amont
  (`create_instance.yml`, `openstack.cloud.server`, cloud-init) et mappées aux groupes
  d'inventaire (`tfm_app`, `tfm_db`, `tfm_proxy`, `tfm_puppet`).
- **Cycle de vie** — bootstrap (nouvelles VM) → deploy (stack) → provisioning (objets
  Foreman), chaque étape isolée par des tags Ansible.

## Pour commencer

### Prérequis

- Poste de contrôle Debian 12 (Python 3, pip, virtualenv)
- Accès SSH à l'infrastructure cible
- Identifiants OpenStack pour la création des VM (`openstack` CLI / clouds.yaml)
- Fichier de mot de passe Vault (`ansible.cfg` → `vault_password_file = .vaultpass`)

### Installation

```bash
# 1. Cloner avec les submodules
git clone --recurse-submodules --shallow-submodules <repo>
cd ansible-foreman
git submodule update --init --recursive

# 2. Virtualenv Python
apt-get -qy install python3 python3-pip virtualenv
virtualenv -p python3 .venv
.venv/bin/pip3 install -r requirements.txt
# psycopg2 nécessite libpq-dev pour "pg_config"

# 3. Collections & rôles
export ANSIBLE_COLLECTIONS_PATH=./collections
ansible-galaxy collection install -r roles/requirements.yml
export ANSIBLE_ROLES_PATH=./roles
ansible-galaxy role install -r roles/requirements.yml

# 4. Vérification : pas de submodule manquant
git submodule status | grep '^-' && echo "Submodules manquants !" || echo "OK"
```

## Flux de déploiement type

```bash
source .venv/bin/activate

# 1. Créer les instances OpenStack (groupes d'inventaire tfm_*)
.venv/bin/ansible-playbook -i inventory/opn playbooks/create_instance.yml --limit tfm

# 2. Déployer tout le stack Foreman
.venv/bin/ansible-playbook -i inventory/opn playbooks/deploy_foreman.yml

# 3. Provisionner les objets Foreman (organisations, host groups, templates, ...)
.venv/bin/ansible-playbook -i inventory/opn playbooks/deploy_foreman.yml --tags provisioning
```

Ou utiliser le script fourni :

```bash
./run_prov.sh     # git pull + submodule update + création instances + deploy + provisioning
./run_update.sh   # git pull + submodule update --init --recursive --remote
```

### Déployer des couches individuellement

```bash
ansible-playbook -i inventory/opn playbooks/foreman/foreman_puppet.yml --tags puppet
ansible-playbook -i inventory/opn playbooks/foreman/foreman_db.yml     --tags db
ansible-playbook -i inventory/opn playbooks/foreman/foreman_app.yml    --tags app
ansible-playbook -i inventory/opn playbooks/foreman/foreman_proxy.yml  --tags proxy,oauth

# + fixdhcp pour Debian >10 avec OMAPI cassé dans le packaging isc-dhcp
ansible-playbook -i inventory/opn playbooks/foreman/foreman_proxy.yml  --tags proxy,oauth,fixdhcp
```

> **Remarque** : le nom d'inventaire `opn` est un exemple — le même flux s'applique à
> `lab5`, `mgmt`, etc.

## Tâches courantes

| Objectif | Commande |
|----------|----------|
| Déploiement + provisioning complet | `./run_prov.sh` |
| Upgrade (APT + reboot si nécessaire) | `ansible-playbook -i inventory/opn playbooks/upgrade.yml` |
| Déployer les agents de monitoring | `ansible-playbook -i inventory/opn playbooks/monitoring/monitoring_agent.yml` |
| Créer un hôte dans Foreman (OpenStack) | `playbooks/create_hosts_openstack.sh` |
| Créer un hôte dans Foreman (VMware) | `ansible-playbook playbooks/create_hosts_vmware.yml` |
| Générer les graphes des playbooks | `./generatesvg.sh` |

## Services annexes

En plus du stack Foreman, le dépôt automatise l'écosystème environnant :

- **DNS** — `deploy_dns.yml` (BIND via `ansible-role-bind`)
- **LDAP** — `deploy_ldap.yml` (OpenLDAP via `ansible-openldap`, schémas sous `files/openldap/`)
- **Monitoring** — Icinga2 (collection `icinga.icinga`): serveurs dédiés
  `monitoring_{db,web,app,sat}` plus agents déployés sur chaque hôte (`monitoring_agent.yml`)
- **Accès distant** — Guacamole (`deploy_guacamole.yml`)
- **SSO/Keycloak** — intégration optionnelle (exemple de reverse-proxy dans
  `files/apache2_proxy_sso.conf`)

## Gestion des secrets

- **Ansible Vault** est utilisé partout : `vault_password_file = .vaultpass` (`ansible.cfg`),
  fichiers `vault` dédiés dans chaque `group_vars` (all, tfm, monitoring, ldapservers, dns),
  et chaînes inline `!vault` (ex. mots de passe des compute resources OpenStack).
- Commandes de référence : `files/ANSIBLE_VAULT.md`.
- **Ne jamais commiter d'identifiants en clair** — toujours utiliser Ansible Vault, des
  variables d'environnement ou un coffre dédié.

## Prérequis (requirements)

Voir `requirements.txt` (Ansible, ansible-lint, psycopg2, dnspython, passlib, openstacksdk)
et `requirements.yml` pour les collections et rôles Galaxy :

- Collections : `community.general`, `community.postgresql`, `community.mysql`,
  `community.crypto`, `devsec.hardening`, `theforeman.foreman`, `theforeman.operations`,
  `openstack.cloud`, `icinga.icinga`, `middleware_automation.keycloak`
- Rôles : `geerlingguy.mysql`, `geerlingguy.apache`, `bertvv/ansible-role-bind`,
  `robertdebock/ansible-role-grub`, `criecm/ansible-role-openldap`,
  `ajanis/ansible-openldap`, `gcoop-libre/ansible-role-deploy-git-repos`

## Dépannage

- **Problèmes de connexion** → vérifier les clés SSH, l'accès réseau/VPN et que les
  instances OpenStack existent (`openstack server list`).
- **Secrets manquants** → vérifier que le fichier de mot de passe Vault existe et que tous
  les fichiers `vault` sont présents dans `group_vars`.
- **Erreurs de submodules** → `./run_update.sh` ou
  `git submodule update --init --recursive --remote`.
- **Échec de compilation psycopg2** → installer `libpq-dev` sur le poste de contrôle.
- **Zones Icinga2 qui ne rejoignent pas** → vérifier les variables du playbook agent
  (`icinga2_constants.TicketSalt`, `groups['monitoring_app']`) et `.icinga-server-ticketsalt`.
- **Dry run** → toujours valider avec `ansible-playbook --check` avant tout changement
  destructif.

## Graphes des playbooks

Générés avec `ansible-playbook-grapher` (voir `generatesvg.sh`) :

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

## Liens utiles

- [Documentation Foreman](https://www.foreman.com)
- [Documentation Ansible](https://docs.ansible.com)
- [INSTALL.md](INSTALL.md)
- [README.md](README.md)

## Licence / notes

Ce projet est une suite d'automatisation interne. Certaines tâches s'appuient délibérément
sur `ansible.builtin.shell` (installateur Foreman, migrations `foreman-rake`, bootstraps SSL) ;
toujours relire les tâches avant de les exécuter sur des environnements de production.
