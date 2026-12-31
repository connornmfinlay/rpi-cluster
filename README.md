# rpi-cluster

[![CI](https://github.com/connornmfinlay/rpi-cluster/actions/workflows/ci.yml/badge.svg)](https://github.com/connornmfinlay/rpi-cluster/actions/workflows/ci.yml) · [See it on my portfolio](https://connornmfinlay.github.io/projects/#rpi-cluster)

Standalone Ansible playbooks for administering a Raspberry Pi cluster.

- `apt.yml` — updates the apt cache and upgrades all packages
- `config_ssh.yml` — provisions a public key into each host's `authorized_keys`
- `go-config.yml` — downloads and installs a pinned Go toolchain version
- `user-creation.yml` / `input.yml` — creates a standard sudo user (fixed name) or prompts interactively for a username/password
- `host_info.yml` — gathers and prints distro/version facts
- `monitoring.yml` — reports current CPU, RAM, and disk usage per host

Install the one extra collection first: `ansible-galaxy collection install -r requirements.yml`

## Related projects

- [agentwatch](https://github.com/connornmfinlay/agentwatch): monitoring and guardrails for AI coding agents
- [golang](https://github.com/connornmfinlay/golang): small Go projects
- [Portfolio](https://connornmfinlay.github.io/) and [CV](https://connornmfinlay.github.io/cv/)
