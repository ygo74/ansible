Role Name
=========

Install and configure MongoDB 7.0 as a replica set (`rs0` by default) on
RedHat Enterprise Linux nodes. The role installs the official `mongodb-org`
packages, deploys `mongod.conf` with keyfile authentication, distributes
the same keyfile to every node, initiates the replica set with
`community.mongodb.mongodb_replicaset`, waits for a primary with
`community.mongodb.mongodb_status`, and creates an admin user with
`community.mongodb.mongodb_user`.

Requirements
------------

- Ansible 2.16+ (see `venv_requirements.txt` at the repository root).
- The `community.mongodb` collection (>= 1.8.1, < 2.0.0). Install it from
  the repository root before running the playbook:

      ansible-galaxy collection install -r collections/requirements.yml

  The same version pin is declared as a dependency of this repository's
  collection in `galaxy.yml` at the repository root. Installing the
  collection also pulls its own dependencies (`community.general`,
  `ansible.posix`).
- 3 RedHat Enterprise Linux 8/9 nodes, reachable over SSH with sudo access:
  - TCP port 27017 open between the nodes.
  - The nodes must be able to reach each other by the address used in
    `ansible_host` (IP or resolvable hostname).
  - Internet access to `repo.mongodb.org` and `pgp.mongodb.com`.
- `pymongo` 4+ is required on the target nodes by `community.mongodb`
  1.8.x. The role installs it with `pip` (the RHEL `python3-pymongo`
  package is too old for this collection version).
- `mongodb_admin_password` must be set, preferably through Ansible Vault
  (see `inventories/mongodb/README.md`). The role fails with a clear
  message if it is empty.

Role Variables
--------------

A description of the settable variables for this role:

| Variable | Default | Description |
|----------|---------|-------------|
| `mongodb_version` | `7.0` | MongoDB version to install |
| `mongodb_major_version` | `7.0` | Major version used for the repository URLs |
| `mongodb_port` | `27017` | Port mongod listens on |
| `mongodb_bind_ip` | `127.0.0.1` | IP(s) mongod binds to. The example inventory sets it to `{{ ansible_host }}` per node |
| `mongodb_db_path` | `/var/lib/mongodb` | Data directory |
| `mongodb_log_path` | `/var/log/mongodb/mongod.log` | Log file |
| `mongodb_config_path` | `/etc/mongod.conf` | mongod configuration file |
| `mongodb_keyfile_path` | `/etc/mongod.keyfile` | Replica set keyfile (mode 0400, generated once on the first node) |
| `mongodb_repl_set_name` | `rs0` | Replica set name |
| `mongodb_admin_user` | `admin` | Admin user created in the `admin` database |
| `mongodb_admin_password` | `""` (required) | Admin password. Set it with Ansible Vault, never in clear text in the repo |
| `mongodb_admin_created_marker` | `/etc/mongodb_admin_created` | Marker file touched after the admin user is created through the localhost exception; while it exists the user-creation task is skipped |
| `mongodb_packages` | `mongodb-org`, `mongodb-mongosh` | Packages installed from the official MongoDB repository |
| `mongodb_pymongo_version` | `>=4` | pymongo version installed on the target nodes with pip |

Dependencies
------------

- `community.mongodb` (>= 1.8.1, < 2.0.0), declared in `galaxy.yml` at
  the repository root and in `collections/requirements.yml`.

Example Playbook
----------------

    - hosts: mongodb
      become: true
      roles:
        - linux_mongodb

Or run the playbook provided with this repository (from the repository root):

    ansible-galaxy collection install -r collections/requirements.yml
    ansible-playbook -i inventories/mongodb/inventory.yml playbooks/deploy_mongodb_replicaset.yml --ask-vault-pass

License
-------

MIT

Author Information
------------------

Yannick GOBERT
