<!--
SPDX-FileCopyrightText: 2026 spatterlight

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Updating the role for a new Wazuh release

Renovate watches the `wazuh/wazuh-manager` Docker tag and opens version-bump PRs automatically. `wazuh_version` in `defaults/main.yml` drives all three container images, but the files below follow upstream's and need to be compared by hand on each new release.

## Step 1 — Compare the container configuration

With a working clone of [wazuh/wazuh-docker](https://github.com/wazuh/wazuh-docker):

```sh
git fetch --tags
git diff v<old-version> v<new-version> -- single-node/ build-docker-images/ docs/ref/
```

| Upstream | Role |
| -------- | ---- |
| `single-node/docker-compose.yml` | `templates/*/env.j2`, `templates/systemd/*.service.j2` |
| `build-docker-images/wazuh-dashboard/config/wazuh_dashboard_config.sh` | `templates/dashboard/opensearch_dashboards.yml.j2` |
| `build-docker-images/wazuh-manager/config/permanent_data.env` | the directories in `tasks/install_manager.yml` |
| `docs/ref/credentials.md` | the password rules in `tasks/validate_config.yml` |

The role differs from upstream on purpose here:

- `server.ssl.enabled` is `false`, because Traefik terminates TLS
- `opensearch_dashboards.yml` contains the dashboard's secrets, and is mounted read-only. `DASHBOARD_CONFIG_FILE` points elsewhere, so that the container does not try to change it

## Step 2 — Compare the manager configuration

```sh
docker run --rm --entrypoint=cat docker.io/wazuh/wazuh-manager:<version> /etc/wazuh-manager/wazuh-manager.conf
```

Run it for the old and the new version, and port the differences to `templates/manager/wazuh-manager.yml.j2`.

## Step 3 — Compare the migration tool

`files/wazuh-migrate-identity.py` is an unmodified copy of [upstream's](https://github.com/wazuh/wazuh/blob/main/tools/migration/wazuh-migrate-identity.py). Replace it with the one from the new version's tag. `tasks/upgrade_wazuh.yml` and `tasks/upgrade_wazuh_import.yml` rely on its exit codes and some of its messages.

## Step 4 — Verify

```sh
just prek-run-on-all
```

Then run the Molecule scenarios (see [`molecule/README.md`](../molecule/README.md)).
