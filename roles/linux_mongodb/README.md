Role Name
=========

Install and configure MongoDB 7.0 as a replica set (`rs0` by default) on
Linux nodes. The role installs the official `mongodb-org` packages, deploys
`mongod.conf` with keyfile authentication, distributes the same keyfile to
every node, initiates the replica set once on the first node of the play,
and creates an admin user.

Requirements
------------

- Ansible 2.16+ (see `venv_requirements.txt` at the repository root).
- 3 Linux nodes, reachable over SSH with sudo access:
  - Debian 11/12 or Ubuntu 22.04/24.04, or RHEL 8/9.
  - TCP port 27017 open between the nodes.
  - The nodes must be able to reach each other by the address used in
    `ansible_host` (IP or resolvable hostname).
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

Dependencies
------------

None.

Example Playbook
----------------

    - hosts: mongodb
      become: true
      roles:
        - linux_mongodb

Or run the playbook provided with this repository (from the repository root):

    ansible-playbook -i inventories/mongodb/inventory.yml playbooks/deploy_mongodb_replicaset.yml --ask-vault-pass

License
-------

MIT

Author Information
------------------

Yannick GOBERT
