# RHDH LOCAL AAP

This repo provides a working example how to setup the red hat ansible selfservice automation portal on podman instead of openshift. This will include different projects:
- [RHDH Local](https://github.com/redhat-developer/rhdh-local)
- [AAP](http://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/)
- [Ansible Backstage Plugins](https://github.com/ansible/ansible-backstage-plugins)


Due to its complexity, we expect AAP to be deployed and accessible to test the Oauth2 Workflow.  
Ansible Backstage Plugins will be installed locally.  
Ansible is used to deploy the project.

To come as close to an productive setup, we will deploy an reverse proxy with TLS Termination.

## Quickstart

```bash
ansible-vault decrypt vault.yml

ansible-playbook -i inventory.yml install-rhdh-local.yml
```