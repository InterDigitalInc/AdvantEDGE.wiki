The AdvantEDGE repo comes with a set of Ansible playbooks to streamline platform environment setup.

>**IMPORTANT NOTE**<br>
Playbook installation is _Beta_ and currently supports only the runtime environment.

## Ansible Installation

To run playbooks, you must first install ansible on your management system. This machine can be one of your AdvantEDGE platform cluster nodes or any other system with SSH access to the cluster.

Official install procedure and Ansible documentation can be found [here](https://docs.ansible.com/)

```
# Ubuntu install procedure
sudo apt-get update
sudo apt-get install software-properties-common
sudo apt-add-repository --yes --update ppa:ansible/ansible
sudo apt-get install ansible
```

## Playbook Inventory Configuration

Playbooks require an inventory of hosts where playbook tasks will be run. The _hosts.ini_ inventory file is used to configure the list of hosts. It can be found in the AdvantEDGE [playbooks folder](https://github.com/InterDigitalInc/AdvantEDGE/tree/master/playbooks).

AdvantEDGE hosts are grouped into master, worker and cluster hosts. These groups are used by the playbooks to run group-specific tasks for each of the managed hosts. 

You must update the _hosts.ini_ inventory file to match your setup before running the playbooks.

## Usage

To run a playbook you must:
- Enable SSH access to your managed hosts
- Update the _hosts.ini_ inventory file with host IP addresses and user names
- Run the playbook using the _ansible-playbook_ command

```
# Install Runtime Environment
ANSIBLE_CONFIG=./ansible.cfg ansible-playbook install-runtime-env.yml

# Uninstall Runtime Environment
ANSIBLE_CONFIG=./ansible.cfg ansible-playbook uninstall-runtime-env.yml
```

>**NOTE**<br>
You will be prompted for SSH & sudo passwords when you run a playbook. This allows ansible to connect to the managed hosts and to run tasks with elevated privileges when necessary.
