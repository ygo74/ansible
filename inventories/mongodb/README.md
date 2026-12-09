# MongoDB replica set inventory

Example inventory for a 3-node MongoDB 7.0 replica set (`rs0`) on
RedHat Enterprise Linux 8/9.

## 0. Install the community.mongodb collection

The playbook uses the `community.mongodb` collection (>= 1.8.1, < 2.0.0).
Install it from the repository root before the first run:

```bash
ansible-galaxy collection install -r collections/requirements.yml
```

`pymongo` 4+ is required on the target nodes by this collection version;
the role installs it with `pip` (the RHEL `python3-pymongo` package is
too old).

## 1. Fill in your nodes

Edit `inventory.yml` and replace the example addresses (`192.168.1.11`,
`192.168.1.12`, `192.168.1.13`) with the real IPs or resolvable hostnames
of your 3 nodes, and `ansible_user` with your SSH user. The nodes must be
able to reach each other on TCP port 27017 using these addresses.

Prerequisites per node:

- RedHat Enterprise Linux 8/9
- SSH access with sudo
- Internet access to `repo.mongodb.org` and `pgp.mongodb.com`

## 2. Set the admin password with Ansible Vault

```bash
cp inventories/mongodb/group_vars/mongodb/vault.yml.example inventories/mongodb/group_vars/mongodb/vault.yml
# Edit vault.yml and replace CHANGE_ME with a strong password,
# then encrypt it:
ansible-vault encrypt inventories/mongodb/group_vars/mongodb/vault.yml
```

Never commit a real password in clear text. The role fails with a clear
message if `mongodb_admin_password` is empty.

## 3. Run the playbook (from the repository root)

```bash
ansible-playbook -i inventories/mongodb/inventory.yml playbooks/deploy_mongodb_replicaset.yml --ask-vault-pass
```

## What the playbook does

1. Installs MongoDB 7.0 from the official MongoDB repository, plus
   `pymongo` 4+ with `pip` (required by `community.mongodb`).
2. Generates the replica set keyfile once on the first node and
   distributes the same keyfile to the other nodes (mode `0400`).
3. Deploys `/etc/mongod.conf` with keyfile authentication and
   `replSetName: rs0`, then starts `mongod`.
4. Initiates the replica set with `community.mongodb.mongodb_replicaset`
   (idempotent: re-running the playbook does not re-initiate it), then
   waits for a primary with `community.mongodb.mongodb_status`.
5. Creates the `admin` user (role `root`) in the `admin` database with
   `community.mongodb.mongodb_user` (through the localhost exception on
   first run) and verifies the installation with
   `community.mongodb.mongodb_info`.

## Check the cluster

```bash
mongosh -u admin -p --authenticationDatabase admin --eval 'rs.status()'
```
