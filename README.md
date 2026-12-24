# ansible-apps_hstr

[![Galaxy Role](https://img.shields.io/badge/galaxy-apps_hstr-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/apps_hstr)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-apps_hstr.svg)](https://github.com/lotusnoir/ansible-apps_hstr/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-apps_hstr?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/apps_hstr)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/apps_hstr)](https://galaxy.ansible.com/lotusnoir/apps_hstr)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

Installs hstr (an interactive search in the shell history) and optionally adds its bash configuration to the .bashrc of root, of existing users and of future users.

The configuration added to `.bashrc` is the one printed by the installed version of hstr (`hstr --show-configuration`): `hh` alias, history settings and `Ctrl-r` binding. No `.bashrc` is modified by default.

## Requirements

- EPEL repository on Rocky Linux and Oracle Linux (see `ansible-system_repo_epel`)

## Supported platforms

| OS | Versions |
|----|----------|
| Ubuntu | jammy, noble, resolute |
| Debian | bullseye, bookworm, trixie |
| Rocky | 8, 9, 10 |
| OracleLinux | 8, 9, 10 |
| RedHat | 8, 9, 10 |

## Benchmark

Mean time spent in the role during its CI tests, in a container. The second run has nothing to change.

| Distribution | First run | Second run | Tests |
|--------------|----------:|-----------:|------:|
| debian11 | 31.3 s | 24.9 s | 1 |
| debian12 | 35.5 s | 27.2 s | 1 |
| debian13 | 35.6 s | 25.1 s | 1 |
| oraclelinux10 | 13.7 s | 11.6 s | 1 |
| oraclelinux8 | 57.2 s | 42.6 s | 1 |
| oraclelinux9 | 41.9 s | 26.2 s | 1 |
| redhat10 | 16.5 s | 14.2 s | 1 |
| redhat8 | 36.0 s | 30.1 s | 1 |
| redhat9 | 28.7 s | 20.8 s | 1 |
| rocky10 | 32.7 s | 12.8 s | 1 |
| rocky8 | 37.0 s | 24.3 s | 1 |
| rocky9 | 72.8 s | 22.6 s | 1 |
| ubuntu22 | 38.8 s | 29.4 s | 1 |
| ubuntu24 | 37.5 s | 24.6 s | 1 |
| ubuntu26 | 45.4 s | 30.3 s | 1 |
| **Mean** | **37.4 s** | **24.4 s** | 15 |

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

### Bash configuration

| Variable | Default | Description |
|----------|---------|--------------|
| `hstr_enable_skel` | `false` | Configure `/etc/skel/.bashrc`, copied to the home of users created afterwards. |
| `hstr_enable_user_root` | `false` | Configure `/root/.bashrc`. |
| `hstr_enable_users_all` | `false` | Configure every existing `/home/<directory>/.bashrc`. |
| `hstr_enable_users_list` | `[]` | Names of users to configure. Their home directory is read from the passwd database, `.bashrc` is created if missing. An unknown user is an error. |

### Notes

> Only bash is configured, whatever the login shell of the user is.
>
> Existing `.bashrc` files keep their owner and mode; only the block between the `ANSIBLE MANAGED BLOCK: hstr config` markers is managed. Setting a variable back to `false` does not remove the block.
>
> With hstr 2 (Debian 11, Ubuntu 22.04), selecting a command does not work on kernels >= 6.2 where TIOCSTI is disabled; hstr 3 has a specific configuration for these kernels.
>

## Generated files layout

```text
/etc/skel/.bashrc          (block, when hstr_enable_skel is true)
/root/.bashrc              (block, when hstr_enable_user_root is true)
/home/<directory>/.bashrc  (block, when hstr_enable_users_all is true)
<home>/.bashrc             (block, per user in hstr_enable_users_list)

```

## Tags

| Tag | Scope |
|-----|-------|
| `always` | Entire role — no granular tags defined in this role. |

## Examples

Install hstr without touching any `.bashrc`.

```yaml
---
- hosts: apps_hstr
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_hstr # or lotusnoir.base.apps_hstr
```

Configure root and two users.

```yaml
---
- hosts: apps_hstr
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_hstr # or lotusnoir.base.apps_hstr
  vars:
    hstr_enable_user_root: true
    hstr_enable_users_list: [alice, bob]
```

Configure root, all users of /home and future users.

```yaml
---
- hosts: apps_hstr
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_hstr # or lotusnoir.base.apps_hstr
  vars:
    hstr_enable_skel: true
    hstr_enable_user_root: true
    hstr_enable_users_all: true
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
