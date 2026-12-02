# apt_thirdparty

1. [Overview](#overview)
1. [Example `requirements.yml` for Ansible site](#example-requirementsyml-for-ansible-site)
     * [Example playbook](#example-playbook)
1. [Default variables](#default-variables)
     * [General](#general)
     * [Repository](#repository)
     * [Unattended upgrades](#unattended-upgrades)
1. [Internal variables](#internal-variables)
     * [Repository internals](#repository-internals)
     * [Package internals](#package-internals)
     * [Unattended upgrades internals](#unattended-upgrades-internals)
1. [Development](#development)
1. [License](#license)

# Role: apt_thirdparty

## Overview

This role installs and removes software on Debian-based systems from a
third-party APT repository or from a `.deb` file. Each part runs only when its
variable is defined:

| Part | Variable | What it does |
| --- | --- | --- |
| Repository | `apt_thirdparty_repo_url` | Configures the repository and its signing key, in `deb822` (default) or one-line-style format. |
| Package | `apt_thirdparty_pkg` | Installs the package from the repository, or from a `.deb` file when `apt_thirdparty_pkg_url` is set. |
| Unattended upgrades | `apt_thirdparty_unattended_upgrades: true` | Allows automatic upgrades from the repository. |

Configuring the repository also requires `apt_thirdparty_repo_name` and
`apt_thirdparty_repo_key_url`.

Set `apt_thirdparty_state: absent` to remove what the role has configured.

## Example `requirements.yml` for Ansible site

```yaml
---
roles:
  - name: ansible-suite.apt_thirdparty
    src: git+https://github.com/ansible-suite/ansible-role-apt_thirdparty.git
```

Install the role with `ansible-galaxy role install -r requirements.yml`.

### Example playbook

Install Node.js 24 from the NodeSource repository:

```yaml
---
- hosts: all
  become: true
  roles:
    - ansible-suite.apt_thirdparty
  vars:
    apt_thirdparty_repo_name: nodesource
    apt_thirdparty_repo_key_url: https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key
    apt_thirdparty_repo_url: https://deb.nodesource.com/node_24.x
    apt_thirdparty_repo_suite: nodistro
    apt_thirdparty_pkg: nodejs
    apt_thirdparty_unattended_upgrades: true
```

#### Multiple packages installation example

Replace the package names and URLs with real ones before running. Each name
must match the package name inside the `.deb` file.

```yaml
---
- hosts: all
  become: true
  tasks:
    - name: Installation of multiple third-party packages
      ansible.builtin.include_role:
        name: ansible-suite.apt_thirdparty
      vars:
        apt_thirdparty_pkg: "{{ item.name }}"
        apt_thirdparty_pkg_install_mode: url
        apt_thirdparty_pkg_url: "{{ item.url }}"
      loop:
        - name: package1
          url: https://example.com/package1.deb
        - name: package2
          url: https://example.com/package2.deb
```

## Default variables

### General

#### apt_thirdparty_state
**String**. General state of the role resources (`present` or `absent`).

``` yml
apt_thirdparty_state: present
```

### Repository

#### apt_thirdparty_repo_format
**String**. Format of the repository configuration (`deb822` or `line`).

``` yml
apt_thirdparty_repo_format: deb822
```

#### apt_thirdparty_repo_line_remove
**Boolean**. Automatically clean up legacy line-based repo files if deb822 is active.

``` yml
apt_thirdparty_repo_line_remove: "{{ apt_thirdparty_repo_format != 'line' }}"
```

#### apt_thirdparty_repo_suite
**String**. Distribution release codename (e.g., `bookworm`, `jammy`).

``` yml
apt_thirdparty_repo_suite: "{{ ansible_distribution_release }}"
```

#### apt_thirdparty_repo_components
**List**. List of repository components.

``` yml
apt_thirdparty_repo_components: [main]
```

### Unattended upgrades

#### apt_thirdparty_unattended_upgrades_filename
**String**. Filename for unattended-upgrades configuration.

``` yml
apt_thirdparty_unattended_upgrades_filename: "90unattended-upgrades-{{ apt_thirdparty_repo_name }}"
```

#### apt_thirdparty_unattended_upgrades_origins_patterns
**List**. Patterns defining allowed origins for automatic upgrades. Generated from the repository URL, suite and components,
empty when `apt_thirdparty_unattended_upgrades_allowed_origins` is set.

``` yml
apt_thirdparty_unattended_upgrades_origins_patterns:
  "{{ [] if apt_thirdparty_unattended_upgrades_allowed_origins else apt_thirdparty_repo_unattended_upgrades_origins_patterns }}"
```

#### apt_thirdparty_unattended_upgrades_allowed_origins
**List**. List of allowed origins for unattended upgrades.

``` yml
apt_thirdparty_unattended_upgrades_allowed_origins: []
```


## Internal variables

### Repository internals

#### apt_thirdparty_repo_state
**String**. State of the repository, follows `apt_thirdparty_state`.

``` yml
apt_thirdparty_repo_state: "{{ apt_thirdparty_state }}"
```

#### apt_thirdparty_repo_key_path
**String**. Path of the repository signing key, used by the `line` format.

``` yml
apt_thirdparty_repo_key_path: "/etc/apt/keyrings/{{ apt_thirdparty_repo_name }}.asc"
```

#### apt_thirdparty_repo_line_manage
**Boolean**. Whether the one-line-style tasks run (to configure or to clean up).

``` yml
apt_thirdparty_repo_line_manage: "{{ apt_thirdparty_repo_format == 'line' or apt_thirdparty_repo_line_remove }}"
```

#### apt_thirdparty_repo_line_state
**String**. State of the one-line-style repository file.

``` yml
apt_thirdparty_repo_line_state: "{% if apt_thirdparty_repo_line_remove %}absent{% else %}{{ apt_thirdparty_repo_state }}{% endif %}"
```

#### apt_thirdparty_repo_line_path
**String**. Path of the one-line-style repository file.

``` yml
apt_thirdparty_repo_line_path: "/etc/apt/sources.list.d/{{ apt_thirdparty_repo_name }}.list"
```

#### apt_thirdparty_repo_deb822_manage
**Boolean**. Whether the deb822 tasks run.

``` yml
apt_thirdparty_repo_deb822_manage: "{{ apt_thirdparty_repo_format == 'deb822' }}"
```

#### apt_thirdparty_repo_deb822_state
**String**. State of the deb822 repository.

``` yml
apt_thirdparty_repo_deb822_state: "{{ apt_thirdparty_repo_state }}"
```

#### apt_thirdparty_repo_unattended_upgrades_origins_patterns
**List**. Origins patterns generated from the repository URL, suite and components.

``` yml
apt_thirdparty_repo_unattended_upgrades_origins_patterns: "{{
        ['site=' + apt_thirdparty_repo_url | urlsplit('hostname') +
        ',suite=' + apt_thirdparty_repo_suite] |
        product(apt_thirdparty_repo_components | map('regex_replace', '^(.*)$', 'component=\\1'))
        | map('join', ',')
    }}"
```

### Package internals

#### apt_thirdparty_pkg_state
**String**. State of the package, follows `apt_thirdparty_state`.

``` yml
apt_thirdparty_pkg_state: "{{ apt_thirdparty_state }}"
```

#### apt_thirdparty_pkg_install_mode
**String**. Installation method: `url` when `apt_thirdparty_pkg_url` is defined, otherwise `repo`.

``` yml
apt_thirdparty_pkg_install_mode: "{% if apt_thirdparty_pkg_url is defined %}url{% else %}repo{% endif %}"
```

#### apt_thirdparty_pkg_specifier
**String**. Package name passed to apt, with `=version` appended when `apt_thirdparty_version` is defined.

``` yml
apt_thirdparty_pkg_specifier: "{{ apt_thirdparty_pkg }}{% if apt_thirdparty_version is defined %}={{ apt_thirdparty_version }}{% endif %}"
```

### Unattended upgrades internals

#### apt_thirdparty_unattended_upgrades_state
**String**. State of the unattended-upgrades configuration, follows `apt_thirdparty_state`.

``` yml
apt_thirdparty_unattended_upgrades_state: "{{ apt_thirdparty_state }}"
```


## Development

README.md is **not generated manually**. It is assembled from `docs/*.md` and
comments in `defaults/main.yml` (and `vars/*.yml`):

```bash
make        # help
make doc    # regenerate README.md
make lint   # ansible-lint + yamllint
```

The following rules apply to `defaults/main.yml` and `vars/`:
- Code comments must be in English.
- Give every variable its own block, the easiest approach is to copy
  an existing variable block.
- Write documentation in the comment above the variable. Manually maintained
  sections of the README are in `docs/` (`00`–`02`, `70`–`80`).

## License

[MIT](LICENSE)

