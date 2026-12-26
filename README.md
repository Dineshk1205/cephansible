# lab-ansible

Playbooks run from Ascender (AWX). Inventory comes from Foreman.

- `ceph.yml`: installs a Ceph (Umbrella) cluster with cephadm on Rocky Linux 10 hosts in the `ceph` group.
- `group_vars/all.yml`: shared variables.

Secrets are never stored here. The dashboard password comes from an Ascender survey, and SSH keys live in Ascender credentials.
