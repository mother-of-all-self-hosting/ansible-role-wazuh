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

# Generate the passwords using `pwgen -s 63 5` and add a symbol to each, or some other way.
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
# Used by agents
wazuh_manager_agent_https_host_bind_port: 1517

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

The manager keeps its own copy of `wazuh_manager_indexer_password`. After changing it, also run these commands on the server (adjust the service name and the path to how you/your playbook specifies them, e.g. `mash-wazuh-manager` and `/mash/wazuh/data`):

```sh
systemctl stop wazuh-manager
printf '%s' 'new-password' | docker run --rm -i \
  --mount type=bind,src=/wazuh/data/manager/queue,dst=/var/wazuh-manager/queue \
  --entrypoint=/var/wazuh-manager/bin/wazuh-manager-keystore \
  docker.io/wazuh/wazuh-manager:<your-wazuh-version> -f indexer -k password
systemctl start wazuh-manager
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

# The passwords of the indexer's `wazuh-manager` and `kibanaserver` users
wazuh_manager_indexer_password: "external-password"
wazuh_dashboard_kibanaserver_password: "external-password"

# The certificate authority of the indexer. The manager only accepts a file with the owner `root:101` and the mode `0640`.
wazuh_manager_container_additional_volumes_custom:
  - type: bind
    src: /path/to/indexer-ca.pem
    dst: /etc/wazuh-manager/certs/external-indexer-ca.pem
    options: readonly
wazuh_dashboard_container_additional_volumes_custom:
  - type: bind
    src: /path/to/indexer-ca.pem
    dst: /usr/share/wazuh-dashboard/config/certs/external-indexer-ca.pem
    options: readonly

wazuh_manager_configuration_extension_yaml: |
  indexer:
    ssl:
      certificate_authorities:
        - /etc/wazuh-manager/certs/external-indexer-ca.pem

wazuh_dashboard_opensearch_dashboards_yml_extension_yaml: |
  opensearch.hosts: "https://my-external-indexer:9200"
  opensearch.ssl.certificateAuthorities:
    - /usr/share/wazuh-dashboard/config/certs/external-indexer-ca.pem
```

## Agent enrollment

Agents enroll with a token. To have the role create one, add the following configuration to your `vars.yml` file:

```yaml
# Generate this using `pwgen -s 16 1`, or some other way
wazuh_manager_enrollment_token_secret: ""

# Only needed if agents do not use `wazuh_hostname` and port 1517
wazuh_manager_enrollment_token_address: siem.example.com:1234
```

After running the installation command, the token is in `/wazuh/enrollment-token` on the server (or how you/your playbook specifies the path, e.g. `/mash/wazuh/enrollment-token`). Pass it to the agent's installer as `WAZUH_ENROLLMENT_TOKEN`. See the [docs](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html) for more information.

This token does not expire, and any number of agents can use it. To replace or revoke it, change or empty the secret and run the installation command again. Agents that are already enrolled stay enrolled.

To create a token with limits instead, run this command on the server (the container may be named differently, e.g. `mash-wazuh-manager`):

```sh
docker exec wazuh-manager /var/wazuh-manager/bin/wazuh-manager-authd --create-enrollment-token --address wazuh.example.com --ttl 1d --max-uses 1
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

## Sending notifications

Wazuh can send its findings to other services. This needs a channel (where to send them) and a monitor (which ones to send).

For example, to send findings with the level `high` or `critical` to a Matrix room with [alertbot](https://github.com/moan0s/alertbot), a [maubot](https://github.com/maubot/maubot) plugin:

```yaml
wazuh_indexer_notification_channels:
  - config_id: element
    config:
      name: Element
      config_type: webhook
      is_enabled: true
      webhook:
        url: https://matrix.example.com/_matrix/maubot/plugin/alertbot/webhook/YOUR-ROOM-ID
        method: POST
        header_params:
          Content-Type: application/json

wazuh_indexer_alerting_monitors:
  - name: Element
    type: monitor
    monitor_type: doc_level_monitor
    enabled: true
    schedule:
      period:
        interval: 1
        unit: MINUTES
    inputs:
      - doc_level_input:
          indices:
            - wazuh-findings-v5-access-management
            - wazuh-findings-v5-applications
            - wazuh-findings-v5-cloud-services
            - wazuh-findings-v5-network-activity
            - wazuh-findings-v5-other
            - wazuh-findings-v5-security
            - wazuh-findings-v5-system-activity
          queries:
            - id: level
              name: level
              query: 'wazuh.rule.level:("high" OR "critical") AND NOT _exists_:wazuh.case.created_at'
    triggers:
      - document_level_trigger:
          name: Element
          severity: "1"
          condition:
            script:
              source: query[name=level]
              lang: painless
          actions:
            - name: Element
              destination_id: element
              message_template:
                source: !unsafe '{"text": "{{#ctx.alerts}}**{{sample_documents.0._source.wazuh.rule.level}}**: {{sample_documents.0._source.wazuh.rule.title}} ({{sample_documents.0._source.wazuh.agent.name}})\n\n{{/ctx.alerts}}", "attachments": []}'
```

Then run this command while Wazuh is running, and again whenever you change these variables:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=configure-wazuh-notifications
```

- The variables use the format of the APIs for [channels](https://github.com/wazuh/wazuh-indexer-plugins/blob/v5.0.0/docs/ref/modules/notifications/api.md) and [monitors](https://docs.opensearch.org/latest/observing-your-data/alerting/api/). Text with `{{ }}` for Wazuh needs `!unsafe` in front of it.
- Channels are updated by their `config_id`, and monitors by their `name`. If you remove one from the variables, also delete it in the dashboard.
- Findings from before the first run of a new monitor are not sent.

Wazuh refuses to send notifications to private IP addresses. To allow this, replace its list of refused addresses with one that leaves out the range you need, and run the installation command again. For example, to allow `192.168.0.0/16`:

```yaml
wazuh_indexer_environment_variables_additional_variables: |
  opensearch.notifications.core.http.host_deny_list=127.0.0.0/8,169.254.0.0/16,10.0.0.0/8,172.16.0.0/12,0.0.0.0/8,100.64.0.0/10,192.0.0.0/24,192.0.2.0/24,198.18.0.0/15,192.88.99.0/24,198.51.100.0/24,203.0.113.0/24,224.0.0.0/4,240.0.0.0/4,255.255.255.255/32,::1/128,fe80::/10,fc00::/7,::/128,2001:db8::/32,ff00::/8
```

## Upgrading from Wazuh 4.x

Wazuh 5.x cannot use the data of 4.x, and this role does not support 4.x agents. It refuses to install over existing 4.x data, so you need to start with a new installation:

1. Adjust your `vars.yml` file. Set the passwords and secrets as described [above](#adjusting-the-playbook-configuration), as your old passwords may contain symbols that are no longer allowed. Remove the variables that no longer exist. The role tells you about them.
2. Stop the Wazuh services on the server, and move `/wazuh/data` and `/wazuh/certs` away (or how you/your playbook specifies the path, e.g. `/mash/wazuh/data`).
3. Run the installation command.
4. Uninstall the 4.x agents, then install 5.x agents and [enroll them](#agent-enrollment).

Groups, API users, dashboards and other customizations have to be recreated. Rules and decoders of 4.x do not work anymore, and integration scripts are replaced by [notifications](#sending-notifications). **Wazuh 5.x silently drops events that it cannot decode**, unless you [turn on indexing for unclassified events](https://github.com/wazuh/wazuh/blob/v5.0.0/docs/ref/modules/engine/README.md#unclassified-events).

## Deploying agents via wazuh-ansible

The [wazuh/wazuh-ansible](https://github.com/wazuh/wazuh-ansible) repository provides an official Ansible playbook for installing the Wazuh agent on managed hosts. It is best used as a git submodule checked out to the same version tag as your Wazuh server.

Add the submodule to your playbook repository:

```sh
git submodule add https://github.com/wazuh/wazuh-ansible.git submodules/wazuh-ansible
git -C submodules/wazuh-ansible checkout v<your-wazuh-version>
```

Then add the hosts to an `agents` group in your inventory:

```ini
[agents]
agent.example.com
```

Create an [enrollment token](#agent-enrollment) and add it to the relevant host or group vars. It includes the address of the manager:

```yaml
wazuh_enrollment_token: "your-enrollment-token"
```

Finally, run the playbook -- once it finishes you should see the agent show as enrolled in the dashboard!

```sh
ansible-playbook -i inventory/hosts submodules/wazuh-ansible/wazuh-agent.yml
```

## Troubleshooting

User guide is available on [this page](https://documentation.wazuh.com/current/user-manual/wazuh-dashboard/troubleshooting.html).

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu wazuh-(manager/dashboard/indexer)` (or how you/your playbook named the service, e.g. `mash-wazuh-(manager/dashboard/indexer)`).
