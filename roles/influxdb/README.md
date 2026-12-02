# InfluxDB

Deploy InfluxDB OSS 2.x with Docker Compose on Linux hosts in the
`influxdb_servers` inventory group. Install Docker Engine, the Compose v2 plugin
and the repository's Ansible collections first.

## Run

Copy the [example inventory](example/inventory.yml) and [group variables](example/group_vars/influxdb_servers.yml)
into your inventory. Set `container_group_name` and supply
`vault_influxdb_init_password` (at least eight characters) and
`vault_influxdb_init_admin_token` (a randomly generated operator token) in Ansible Vault.

```bash
ansible-playbook -i inventories/staging/hosts.yml playbook.yml --tags influxdb --ask-vault-pass
```

The example playbook also runs independently from the repository root.
Use `influxdb-install` for the full install, `influxdb-config` to apply
settings to an installed service, and `influxdb-deploy` to start the
existing Compose project and wait for its health check.

## Configuration and persistence

- The default image is `influxdb:2.7.12`. Set `influxdb_image` to use a registry mirror or match an existing 2.x deployment.
- The API defaults to `127.0.0.1:8086` on the host. Set `influxdb_bind_ip` and `influxdb_port` to publish a different endpoint. Containers on either shared Docker network can reach the service at `influxdb:8086`.
- The role retains the original project directory `/opt/services/observability/influxDB` and named volume `influxdb_data`. If migrating a customized draft installation, translate `service_dir` to `influxdb_dir`, `docker_networks` to `influxdb_private_network` and `influxdb_public_network`, and `docker_influxdb_init_*` setup credentials and names to `influxdb_init_*`. Confirm the deployed image version before switching tags. Set `influxdb_container_name` to retain an existing custom name.
- On an empty volume, the image creates the user, organization and bucket. Bootstrap password and token files are mounted as Compose secrets. On an initialized volume, manage accounts and rotate credentials through InfluxDB itself.
- `influxdb_cli_configs_path` points to the in-container CLI profile file. Use `/var/lib/influxdb2/influx-configs` to keep the profile with the data volume. For a profile created at the original path, pass `--configs-path /etc/influxdb2/influx-configs` to `influx`.
- To enable native TLS, provision the certificate and key in `{{ influxdb_dir }}/configs/ssl/`, readable by container UID 1000, and set `influxdb_tls_enabled: true`. The container sees this directory at `/etc/influxdb2/ssl/`. The health check probes the local HTTPS endpoint. Restart the service after replacing certificate contents in place.

See [defaults/main.yml](defaults/main.yml) for image, networking, storage, query, TLS and logging settings.
