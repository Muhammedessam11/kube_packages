Ansible Role: kube_packages
=========

This Ansible role installs the required Kubernetes components (kubeadm, kubelet, and kubectl) on Ubuntu-based systems.

Requirements
------------

- Ubuntu 20.04 (Focal) or Ubuntu 22.04 (Jammy)
- Ansible 2.9+
- Root privileges (become: true)

Role Variables
--------------

Currently, the role does not require any custom variables. All defaults are defined in:
- defaults/main.yml

Dependencies
------------

None.

Example Playbook
----------------

- hosts: all
  become: true
  roles:
    - role: kube_packages



Author Information
------------------

- Name: MohamedEssam .
- GitHub Link : https://github.com/Muhammedessam11 .
