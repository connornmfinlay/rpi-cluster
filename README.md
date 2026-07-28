# rpi-cluster

Standalone Ansible playbooks for administering a Raspberry Pi cluster.

- `apt.yml` — updates the apt cache and upgrades all packages
- `config_ssh.yml` — provisions a public key into each host's `authorized_keys`
- `go-config.yml` — downloads and installs a pinned Go toolchain version
- `user-creation.yml` / `input.yml` — creates a standard sudo user (fixed name) or prompts interactively for a username/password
- `host_info.yml` — gathers and prints distro/version facts
- `monitoring.yml` — reports current CPU, RAM, and disk usage per host
