# Immich Ansible role

This is an [Ansible](https://www.ansible.com/) role which installs [Immich](https://immich.app) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

This role *implicitly* depends on:

- [`playbook_help-ar`](https://github.com/P3X-118/playbook_help-ar)
- [`systemd_docker_base-ar`](https://github.com/P3X-118/systemd_docker_base-ar)

Check [defaults/main.yml](defaults/main.yml) for the full list of supported options.

💡 See this [document](docs/configuring-immich.md) for details about setting up the service with this role.
