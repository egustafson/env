# step_cli

Installs [step-cli](https://smallstep.com/docs/step-cli) from [Smallstep's official Debian repository](https://dl.smallstep.com/releases/deb) on Linux hosts.

## Requirements

- Ansible 2.12 or later
- Target hosts running a supported Linux distribution (see [Platforms](#platforms))
- `become: true` (root privileges required for package installation)

## Platforms

| Family | Distributions |
|--------|--------------|
| Debian | Ubuntu 20.04 (focal), 22.04 (jammy), 24.04 (noble) |
| Debian | Debian 11 (bullseye), 12 (bookworm), 13 (trixie) |

## Role Variables

All variables have defaults defined in `defaults/main.yml`.

### Installation

| Variable | Default | Description |
|----------|---------|-------------|
| `step_cli_install_method` | `"package"` | `"package"` uses apt repository; `"binary"` downloads the binary directly (for future use). |
| `step_cli_version` | `"latest"` | Version to download. Used only when `install_method` is `"binary"`. Accepts a version string (e.g. `"0.24.4"`) or `"latest"`. |
| `step_cli_install_dir` | `"/usr/local/bin"` | Destination directory for the binary. Used only when `install_method` is `"binary"`. |

## Dependencies

None.

## Example Playbook

### Install step-cli (package manager, default)

```yaml
- name: Install step-cli
  hosts: all
  become: true
  roles:
    - role: step_cli
```

### Run with specific tag

```bash
ansible-playbook tools.yml --tags step_cli
```

## Task Flow

```
tasks/main.yml
├── include install_apt.yml    (Debian/Ubuntu, package method)
│   ├── Install prerequisites (curl, gnupg, apt-transport-https)
│   ├── Download Smallstep GPG signing key
│   ├── Add Smallstep apt repository
│   └── Install step-cli package
├── Verify installation        (step version)
└── Show installed version     (debug output)
```

## About step-cli

**step-cli** is a toolkit for working with X.509 certificates, cryptographic keys, and certificate-based identities, developed by Smallstep. It includes utilities for:

- Certificate management (creation, renewal, verification)
- PKI operations and certificate authority (CA) interactions
- Cryptographic key operations
- mTLS (mutual TLS) setup and configuration
- Certificate-based identity workflows

For more information, see the [official documentation](https://smallstep.com/docs/step-cli).

## License

Apache-2.0
