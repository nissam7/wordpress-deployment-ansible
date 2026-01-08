# WordPress Deployment using Ansible

This project automates a production-ready WordPress deployment using Ansible.

## Features
- Nginx + PHP-FPM + MariaDB
- Domain-based access
- SSL (Let's Encrypt)
- phpMyAdmin
- Secure SFTP access
- Zero manual configuration on slave nodes

## Usage

```bash
vars.yml
ansible-playbook site.yml

