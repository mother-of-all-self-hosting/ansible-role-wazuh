<!--
SPDX-FileCopyrightText: 2020 Aaron Raimist
SPDX-FileCopyrightText: 2020 Chris van Dijk
SPDX-FileCopyrightText: 2020 Dominik Zajac
SPDX-FileCopyrightText: 2020 Mickaël Cornière
SPDX-FileCopyrightText: 2020-2024 MDAD project contributors
SPDX-FileCopyrightText: 2020-2025 Slavi Pantaleev
SPDX-FileCopyrightText: 2022 François Darveau
SPDX-FileCopyrightText: 2022 Julian Foad
SPDX-FileCopyrightText: 2022 Warren Bailey
SPDX-FileCopyrightText: 2023 Antonis Christofides
SPDX-FileCopyrightText: 2023 Felix Stupp
SPDX-FileCopyrightText: 2023 Julian-Samuel Gebühr
SPDX-FileCopyrightText: 2023 Niels Bouma
SPDX-FileCopyrightText: 2023 Pierre 'McFly' Marty
SPDX-FileCopyrightText: 2023, 2024 Gergely Horváth
SPDX-FileCopyrightText: 2023, 2024 MASH project contributors
SPDX-FileCopyrightText: 2024 Philipp Homann
SPDX-FileCopyrightText: 2024 Thomas Miceli
SPDX-FileCopyrightText: 2024-2026 Suguru Hirahara
SPDX-FileCopyrightText: 2025 IUCCA
SPDX-FileCopyrightText: 2026 spatterlight

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up Wazuh

This is an [Ansible](https://www.ansible.com/) role which installs [Wazuh](https://wazuh.com/) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

Wazuh is an open-source security platform.

See the project's [documentation](https://documentation.wazuh.com/current/index.html) to learn what Wazuh does and why it might be useful to you.

## Prerequisites

To deploy Wazuh using this role it is necessary that:

1. The [ansible.posix](https://github.com/ansible-collections/ansible.posix) collection be installed. This is needed to support modifying the sysctl `vm.max_map_count` setting.
2. The [community.crypto](https://github.com/ansible-collections/community.crypto) collection be installed. This is needed to create the certificates that the Wazuh components use.
3. The [cryptography](https://cryptography.io/) Python library be available on the target host. This can be installed via `apt install python3-cryptography` on Debian systems.

Wazuh [requires](https://documentation.wazuh.com/current/deployment-options/docker/wazuh-container.html) at least 4 CPU cores, 8 GB of RAM and 50 GB of storage.

## Adjusting the playbook configuration

To enable Wazuh with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# wazuh                                                                #
#                                                                      #
########################################################################

wazuh_enabled: true

# Generate the passwords using `for i in 1 2 3 4 5; do echo "$(pwgen -s 40 1)-Aa1"; done`, or some other way.
# They need 12 to 64 characters, with at least one uppercase letter, lowercase letter, digit and symbol (one of `.,_+:@%^=~-`).

# For logging in to the dashboard as `admin`
wazuh_indexer_admin_password: ""

# For logging in to the manager API as `wazuh`
wazuh_manager_api_admin_password: ""

# For the components to log in to each other
wazuh_indexer_kibanaserver_password: ""
wazuh_manager_indexer_password: ""
wazuh_manager_api_internal_client_password: ""

# Generate this using `pwgen -s 64 1`, or some other way
wazuh_dashboard_cookie_password: ""

# Generate this using `openssl rand -base64 32`
wazuh_dashboard_ai_assistant_encryption_key: ""

########################################################################
#                                                                      #
# /wazuh                                                               #
#                                                                      #
########################################################################
```

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, Wazuh becomes available at the specified hostname like `https://example.com`.

To get started, open the URL with a web browser to log in to the dashboard.

To log in to the dashboard use the `admin` username and your `wazuh_indexer_admin_password` configured credential.

### Exposing ports

By default no ports are exposed, but you'll most likely want to adjust this:

```yaml
# Used by Wazuh 5.x agents
wazuh_manager_agent_https_host_bind_port: 1517

# Used by Wazuh 4.x agents to send events
wazuh_manager_agent_host_bind_port: 1514

# Used by Wazuh 4.x agents to enroll
wazuh_manager_authd_host_bind_port: 1515

# Access to the Wazuh manager API, you probably don't need this
wazuh_manager_api_host_bind_port: 55000
```

See the [upstream documentation](https://documentation.wazuh.com/current/getting-started/architecture.html#required-ports) for the full list of Wazuh ports and their purposes.

### Setting the addresses of the manager

Agents check that the certificate of the manager has the name or IP address they connect to. By default this is only `wazuh_hostname`. If your agents use others, list all of them:

```yaml
wazuh_manager_agent_certificate_names:
  - wazuh.example.com
  - siem.example.com
  - 192.0.2.10
```

### Changing passwords

Wazuh only reads the passwords when it starts for the first time. To change one later, use [upstream's `password-tool.sh`](https://github.com/wazuh/wazuh-docker/blob/main/docs/ref/credentials.md#changing-a-password-later) in the `wazuh-indexer` or `wazuh-manager` container, set the variable to the same password, and run the installation command again.

The manager keeps its own copy of `wazuh_manager_indexer_password`. After changing it, also run this command on the server and restart the manager (the container may be named differently, e.g. `mash-wazuh-manager`):

```sh
printf '%s' 'new-password' | docker exec -i wazuh-manager /var/wazuh-manager/bin/wazuh-manager-keystore -f indexer -k password
```

### Backing up the certificate authority

Agents only trust the certificate authority in `/wazuh/certs/root-ca.pem` and `/wazuh/certs/root-ca-key.pem` (or how you/your playbook specifies the path, e.g. `/mash/wazuh/certs`). Back up both files. If you lose the key, the role can no longer create certificates that your agents trust.

## Extending the manager configuration

Settings of the [manager configuration](https://documentation.wazuh.com/current/user-manual/reference/wazuh-manager-conf/index.html) can be changed as YAML:

```yaml
wazuh_manager_configuration_extension_yaml: |
  vulnerability-detection:
    enabled: false
```

See [`templates/manager/wazuh-manager.yml.j2`](../templates/manager/wazuh-manager.yml.j2) for the default configuration.

💡 Vulnerability detection stores about 10 GB of data.

## External indexer mode

To use an external Wazuh indexer instead of the bundled one:

```yaml
wazuh_indexer_enabled: false
wazuh_manager_indexer_url: "https://my-external-indexer:9200"

# The password of the indexer's `wazuh-manager` user
wazuh_manager_indexer_password: "external-password"
```

## Agent enrollment

Wazuh 5.x agents enroll with a token. To create one, run this command on the server (the container may be named differently, e.g. `mash-wazuh-manager`):

```sh
docker exec wazuh-manager /var/wazuh-manager/bin/wazuh-manager-authd --create-enrollment-token --address wazuh.example.com --ttl 30d
```

Pass it to the agent's installer as `WAZUH_ENROLLMENT_TOKEN`. See the [docs](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html) for more information.

Wazuh 4.x agents can enroll without a password by default. To require a password:

```yaml
wazuh_enrollment_password: "your-enrollment-password"
```

## Centralized configuration (agent.conf)

Set `wazuh_agent_conf` to configure the agent.conf file of the `default` group:

```yaml
wazuh_agent_conf: |
  <agent_config os="Linux">
    <localfile>
      <location>/var/log/example.log</location>
      <log_format>syslog</log_format>
    </localfile>
  </agent_config>
```

See the [docs](https://documentation.wazuh.com/current/user-manual/reference/centralized-configuration.html) for more information and what can be configured here.

## Upgrading from Wazuh 4.x to 5.x

Wazuh 5.x cannot use the data of 4.x. The role refuses to install over it, and has a command that moves your agents, groups and API users instead. Agents reconnect without any change to them.

These need to be recreated by hand:

- Custom rules, decoders, lists and integration scripts. **Wazuh 5.x silently drops events that it cannot decode**, unless you [turn on indexing for unclassified events](https://github.com/wazuh/wazuh/blob/v5.0.0/docs/ref/modules/engine/README.md#unclassified-events)
- Syslog input, agent labels, email alerts, active response and dashboards

Old alerts can be [imported afterwards](#importing-old-alerts).

First, adjust your `vars.yml` file:

1. Set the passwords and secrets as described [above](#adjusting-the-playbook-configuration). Your old passwords may contain symbols that are no longer allowed.
2. Remove the variables that no longer exist. The command tells you about them.
3. Set `wazuh_manager_agent_certificate_names` to [the addresses your agents use](#setting-the-addresses-of-the-manager), and expose port `1517`.

Then run the upgrade:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=upgrade-wazuh
```

If you have customizations which would be lost, the command lists them and stops before changing anything. To upgrade without them, add `--extra-vars="wazuh_force_upgrade=true"`.

Agents are disconnected for about 5 minutes. Each of them stores up to about 1,000 log lines during this time, and drops the rest.

If the command fails, run it again. It either continues, or tells you how to recover.

**The old data and certificates are kept** in `/wazuh/data-auto-upgrade-backup` and `/wazuh/certs-auto-upgrade-backup` (or how you/your playbook specifies the path, e.g. `/mash/wazuh/data-auto-upgrade-backup`), until you **manually decide to delete them**. To go back to Wazuh 4.x, stop the services, move the new `data` and `certs` directories away, rename the backups to `data` and `certs`, and install the earlier version of this role with your earlier `vars.yml`.

### Importing old alerts

Alerts of Wazuh 4.x are not moved by the upgrade. To import them, run this command at any time while you still have the old data:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=import-wazuh-v4-alerts
```

You can then find them in the dashboard with the `restored-wazuh-*` index pattern.

- While running, it needs free disk space of about twice the size of `/wazuh/data-auto-upgrade-backup/indexer`, and an additional 2 GB of RAM.
- The indexer has a limited number of shards, which is enough for about 7 months of alerts. To import only some of them, add for example `--extra-vars="wazuh_import_v4_alerts_indices=wazuh-alerts-4.x-2026.12.*"`.
- Wazuh never deletes the imported alerts by itself. To delete them, delete the indices whose names start with `restored-wazuh-`, for example on the "Index Management" page of the dashboard.

### Upgrading the agents

Wazuh 4.x agents keep sending events, but have no inventory, file integrity, vulnerability or active response data until they are upgraded. See the [docs](https://documentation.wazuh.com/current/user-manual/agent/agent-management/upgrade-agents-remotely.html) for how to do so.

- Agents need to be on version 4.14.0 or later, and connected over TCP.
- Install `openssl` on Linux agents first. Without it, they do not verify the certificate of the manager.
- An upgraded agent cannot connect to Wazuh 4.x again.

## Deploying agents via wazuh-ansible

The [wazuh/wazuh-ansible](https://github.com/wazuh/wazuh-ansible) repository provides an official Ansible role for installing the Wazuh agent on managed hosts. It is best used as a git submodule checked out to the same version tag as your Wazuh server.

Add the submodule to your playbook repository:

```sh
git submodule add https://github.com/wazuh/wazuh-ansible.git submodules/wazuh-ansible
git -C submodules/wazuh-ansible checkout v<your-wazuh-version>
```

Then extend your `ansible.cfg` roles path so Ansible can locate the agent role:

```ini
[defaults]
roles_path = ./roles:./submodules/wazuh-ansible/roles
```

Create an [enrollment token](#agent-enrollment) and add it to the relevant host or group vars. It includes the address of the manager:

```yaml
wazuh_enrollment_token: "your-enrollment-token"
```

Finally, deploy the `wazuh-agent` role to your target host -- once it finishes you should see the agent show as enrolled in the dashboard!

## Troubleshooting

User guide is available on [this page](https://documentation.wazuh.com/current/user-manual/wazuh-dashboard/troubleshooting.html).

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu wazuh-(manager/dashboard/indexer)` (or how you/your playbook named the service, e.g. `mash-wazuh-(manager/dashboard/indexer)`).
