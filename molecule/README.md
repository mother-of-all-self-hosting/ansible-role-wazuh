<!--
SPDX-FileCopyrightText: 2018-2026 Slavi Pantaleev
SPDX-FileCopyrightText: 2019-2022 Aaron Raimist
SPDX-FileCopyrightText: 2019-2023 MDAD project contributors
SPDX-FileCopyrightText: 2023 QEDeD
SPDX-FileCopyrightText: 2024 Fabio Bonelli
SPDX-FileCopyrightText: 2024 Nikita Chernyi
SPDX-FileCopyrightText: 2024-2026 Suguru Hirahara
SPDX-FileCopyrightText: 2026 spatterlight

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Molecule Testing

This role supports [Molecule](https://docs.ansible.com/projects/molecule/), an Ansible testing framework designed for developing and testing Ansible collections, playbooks, and roles.

## Prerequisites

To utilize Molecule you need to prepare several requirements:

- **x86** computer running one of these operating systems that make use of [systemd](https://systemd.io/):
  - **Archlinux**
  - **CentOS**, **Rocky Linux**, **AlmaLinux**, or possibly other RHEL alternatives (although your mileage may vary)
  - **Debian** (10/Buster or newer)
  - **Ubuntu** (18.04 or newer, although [20.04 may be problematic](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/ansible.md#supported-ansible-versions) if you run the Ansible playbook on it)
- `root` access on the computer which Molecule runs against
- [Ansible](http://ansible.com/) program
- [Python](https://www.python.org/)
  - Most distributions install Python by default, but some don't (e.g. Ubuntu 18.04) and require manual installation (something like `apt-get install python3`)
- [Docker](https://www.docker.com)
  - Access to Docker UNIX socket (`/var/run/docker.sock`) is required by default

## Installation

To set up the environment for using Molecule, run the command below on the terminal:

```bash
python3 -m venv ./molecule/venv
source ./molecule/venv/bin/activate
pip3 install -r ./molecule/requirements.txt
```

## What the suite can and cannot tell you

Here is a synopsis of what a successful run proves. Check the scenario itself for details about what are exactly checked.

- The running stack is the version the role pins
- The indexer, the manager and the dashboard are running the configuration this role rendered
- All five passwords reached the accounts they belong to
- The dashboard reached the indexer, and its links have the path prefix
- The certificate that the manager presents to agents is valid for the configured hostname
- The Traefik labels, the additional volumes and the extra container arguments are real
- Agents, groups and API users survive an upgrade from Wazuh 4.x

What it does not prove:

- An agent can actually enroll
- The restored agents can connect

## Scenarios

Currently these testing scenarios are available:

### `default`

The whole role: manager, indexer, dashboard and certificates, with Traefik labels, agent enrollment, a remote agent configuration, additional volumes, extra container arguments and an extended manager configuration.

Vulnerability detection is turned off, because it downloads about 10 GB of data.

Nearly every value the scenario sets differs from the role's own default, so that a value observed on the running stack can be told apart from one the container image or the role default produced.

### `default-stale-container`

Tests that the indexer, the manager and the dashboard are still considered to need a restart when their configuration changed, but the services were not restarted afterwards (e.g. because a previous run failed midway).

### `upgrade`

Installs Wazuh 4.x with an earlier release of this role, and creates agents, groups and an API user in it. It then tests that the current role refuses to install over it, that `upgrade-wazuh` moves everything, that an interrupted upgrade can be resumed, and that `import-wazuh-v4-alerts` restores the alerts.

## Running

By default it is configured to run the scenario on Ubuntu 26.04.

```bash
molecule test --scenario-name default
```

You can utilize other distributions by setting one to the `MOLECULE_DISTRO` environment variable:

```bash
# Ubuntu 24.04
MOLECULE_DISTRO=ubuntu2404 molecule test --scenario-name default

# Debian 13
MOLECULE_DISTRO=debian13 molecule test --scenario-name default
```

## Note about `vm.max_map_count`

OpenSearch refuses to start if `vm.max_map_count` is below 262144, so the role raises a lower value and leaves a higher one alone.

The parameter is **not namespaced** and the scenario's container is privileged, so running this suite locally on a machine with a lower value raises it on that machine, too. `verify.yml` asserts that the value is high enough and that the role did not lower it.
