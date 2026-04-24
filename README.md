# Ansible-Infra-Automation

> **Note:** This repo is a work in progress.

## TODO

- [ ] Set up SSH key-based authentication
- [ ] Add actual host IPs to inventory
- [ ] Uncomment and configure NTP servers in `templates/timesyncd.conf`
- [ ] Add more playbooks as needed

## Usage

```bash
ansible -i ./inventory/hosts ubuntu -m ping --user serveradmin --ask-pass
ansible-playbook ./playbooks/apt.yaml --user serveradmin --ask-pass --ask-become-pass -i ./inventory/hosts
ansible-playbook ./playbooks/zsh.yaml --user serveradmin --ask-pass --ask-become-pass -i ./inventory/hosts
```  