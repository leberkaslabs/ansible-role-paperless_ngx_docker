# Ansible Role: paperless_ngx_docker

[![Ansible Lint](https://github.com/leberkaslabs/ansible-role-paperless_ngx_docker/actions/workflows/ansible-lint.yml/badge.svg)](https://github.com/leberkaslabs/ansible-role-paperless_ngx_docker/actions/workflows/ansible-lint.yml)

Setup Paperless-ngx with Docker Compose.

## Prerequisites

- Ensure you have Ansible installed (e.g. `pip3 install ansible`)
- **Development**: Install the pip packages listed in [requirements.txt](requirements.txt)

## Role Variables

The default values for the variables are set in [defaults/main.yml](defaults/main.yml)

```yaml
- hosts: all
  roles:
    - role: leberkaslabs.paperless_ngx_docker
```

## License

Copyright (c) 2026 Niclas Spreng
