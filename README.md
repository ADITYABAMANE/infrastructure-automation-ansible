Infrastructure Automation using Ansible

In this project, I automated common Linux system administration tasks using Ansible.

What I did in this project

Set up Ansible on a Linux system (WSL Ubuntu)

Created a proper Ansible project structure with:

inventories

group variables

playbooks

roles

Used a custom ansible.cfg for project-level configuration

Defined an inventory with host groups

Created Ansible roles instead of writing everything in one playbook

User Management

Automated Linux user creation using Ansible

Created multiple users using variables and loops

Assigned users to the sudo group

Made user creation idempotent (safe to run multiple times)

Web Server Automation

Automated installation of Nginx

Started and enabled the Nginx service

Used variables instead of hardcoding values

Managed configuration files using Jinja2 templates

Handlers and Configuration

Used Ansible handlers to restart Nginx

Restarted the service only when configuration changed

Followed event-driven automation best practices

Execution

Used a single playbook to run all roles

Verified idempotency by running the playbook multiple times

Tested the setup using curl on the configured port

Tools Used

Ansible

Linux (Ubuntu)

Nginx

YAML

Jinja2

Git and GitHub

How to run
ansible-playbook playbooks/webserver.yml
