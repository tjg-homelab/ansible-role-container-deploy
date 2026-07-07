# Ansible Role: container_deploy

[![CI](https://github.com/tjg-homelab/ansible-role-container-deploy/actions/workflows/ci.yml/badge.svg)](https://github.com/tjg-homelab/ansible-role-container-deploy/actions/workflows/ci.yml)

Deploy Docker containers declaratively from a service list. One role covers
the union of common container shapes:

- image, published ports, volumes, networks, restart policy, command
- inline env and/or a rendered env **file** (secrets stay out of
  `docker inspect`)
- named docker volumes created before the container
- private **registry login**
- an **image-transfer pattern** for hosts that cannot reach the registry
  (pull on a transfer host → `docker save` → controller → target →
  `docker load`)
- an optional **GitLab runner registration hook** (register on first deploy,
  manage global `config.toml` values, restart on config change)
- declarative removal (`state: absent`)

Per-service configuration is data in your inventory; this role is the engine.

## Requirements

- Debian or Ubuntu host with the Docker engine installed (pair with a docker
  engine role) and the Python docker SDK (`python3-docker`)
- The `community.docker` collection
- The image-transfer pattern needs Docker on the transfer host too

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `container_deploy_services` | `[]` | Service list (schema below) |
| `container_deploy_config_dir` | `/opt/container-deploy` | Rendered env files live here |
| `container_deploy_manage_containers` | `true` | `false` = prep only, don't touch containers |
| `container_deploy_default_restart_policy` | `unless-stopped` | Per-service override: `restart_policy` |
| `container_deploy_default_pull` | `true` | Per-service override: `pull` |
| `container_deploy_registry_login` | `false` | Log in to a private registry first |
| `container_deploy_registry_url` / `_username` / `_password` | `""` | Registry credentials (vault the password) |
| `container_deploy_image_transfer_host` | `localhost` | Host that pulls + saves for transfer services |

### `container_deploy_services` entry schema

```yaml
container_deploy_services:
  - name: myapp                  # required — container name (and env file name)
    image: registry.example.com/group/myapp:v3   # required unless absent
    state: started               # started (default) | stopped | absent
    pull: true                   # optional
    restart_policy: unless-stopped   # optional
    command: ""                  # optional
    published_ports:             # optional
      - 127.0.0.1:8080:80
    volumes:                     # optional — binds and named-volume mounts
      - /var/run/docker.sock:/var/run/docker.sock
      - myapp_data:/data
    named_volumes:               # optional — created before the container
      - myapp_data
    networks: []                 # optional
    env:                         # optional — inline (visible in inspect)
      TZ: America/New_York
    env_file_vars:               # optional — rendered to an env file (0640)
      API_TOKEN: "{{ vault_myapp_token }}"

    image_transfer: true         # optional — ship via the transfer host
    transfer_force: false        # optional — re-ship even if image present

    gitlab_runner:               # optional post-deploy registration hook
      config_file: /srv/gitlab-runner/config/config.toml   # HOST path (required)
      url: https://gitlab.example.com
      auth_token: "{{ vault_runner_token }}"   # or registration_token (legacy)
      description: "{{ inventory_hostname }}-docker-runner"
      executor: docker
      docker_image: docker:24.0.4
      docker_privileged: true
      docker_volumes: [/certs/client, /cache]
      concurrent: 1
```

Notes:

- **Image transfer** only runs when the image is missing on the target (or
  `transfer_force: true`). Pin image tags — a moving `latest` will not be
  re-shipped automatically. This is deliberate: it makes plays idempotent
  and fast.
- **Runner hook**: registration is detected via the runner `name` in
  `config.toml`, so it runs once; global config values are enforced every
  play and the container restarts when they change. `config_file` must sit
  inside a volume the container mounts at `/etc/gitlab-runner`.
- **Portainer** is just data:

```yaml
- name: portainer
  image: portainer/portainer-ce:latest
  restart_policy: always
  published_ports: ["8000:8000", "9443:9443"]
  named_volumes: [portainer_data]
  volumes:
    - /var/run/docker.sock:/var/run/docker.sock
    - portainer_data:/data
```

## Example Playbook

```yaml
- hosts: docker_hosts
  roles:
    - role: container_deploy
      vars:
        container_deploy_registry_login: true
        container_deploy_registry_url: registry.example.com:5050
        container_deploy_registry_username: deploy
        container_deploy_registry_password: "{{ vault_registry_password }}"
        container_deploy_services: "{{ my_host_services }}"
```

## License

MIT

## Author

rnissen — part of the [tjg-homelab](https://github.com/tjg-homelab) role collection.
