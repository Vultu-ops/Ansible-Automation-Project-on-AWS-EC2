# Ansible-Automation-Project-on-AWS-EC2
## Project Overview

This project demonstrates how to set up Ansible on AWS EC2 instances and automate server management tasks such as remote file creation, package installation, playbook execution, and role creation.

## Architecture

* Ansible Control Node (EC2 Instance 1)
* Managed Node / Target Server (EC2 Instance 2)
* SSH Key-Based Authentication
* Ansible Inventory
* Ansible Playbooks
* Ansible Roles

## Technologies Used

* AWS EC2
* Ubuntu Linux
* Ansible
* SSH
* YAML
* Git & GitHub

---

## Step 1: Launch EC2 Instances

Create two Ubuntu EC2 instances:

### Instance 1

* Name: ansible-master
* Purpose: Ansible Control Node

### Instance 2

* Name: target-server
* Purpose: Managed Node

### Security Group Rules

Inbound Rules:

| Type | Port | Source   |
| ---- | ---- | -------- |
| SSH  | 22   | My IP    |
| HTTP | 80   | Anywhere |

---

## Step 2: Connect to EC2 Instances

```bash
ssh -i Secretkey.pem ubuntu@<public-ip>
```

---

## Step 3: Update Both Servers

```bash
sudo apt update
sudo apt upgrade -y
```

---

## Step 4: Install Ansible on Master Node

```bash
sudo apt update
sudo apt install software-properties-common -y
sudo apt install ansible -y
```

Verify installation:

```bash
ansible --version
```

---

## Step 5: Generate SSH Key Pair

```bash
ssh-keygen
```

Accept defaults.

Display public key:

```bash
cat ~/.ssh/id_rsa.pub
```

---

## Step 6: Configure Passwordless Authentication

On target server:

```bash
mkdir -p ~/.ssh
vim ~/.ssh/authorized_keys
```

Paste public key generated on ansible-master.

Set permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Test connection:

```bash
ssh ubuntu@<target-private-ip>
```

---

## Step 7: Create Inventory File

```bash
mkdir ~/inventory
cd ~/inventory
vim inventory
```

Inventory:

```ini
[web]
172.31.x.x
```

---

## Step 8: Verify Ansible Connectivity

```bash
ansible all -i inventory -m ping
```

Expected Output:

```text
172.31.x.x | SUCCESS => {
    "ping": "pong"
}
```

---

## Step 9: Execute Ad-Hoc Command

Create file remotely:

```bash
ansible all -i inventory -m shell -a "touch devopsclass"
```

Verify:

```bash
ansible all -i inventory -m shell -a "ls -ltr"
```

---

## Step 10: Create First Playbook

Create playbook:

```bash
vim first-playbook.yml
```

Content:

```yaml
---
- name: Install and Start nginx
  hosts: all
  become: true

  tasks:

    - name: Update apt cache
      apt:
        update_cache: yes

    - name: Install nginx
      apt:
        name: nginx
        state: present

    - name: Start nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

Run playbook:

```bash
ansible-playbook -i inventory first-playbook.yml
```

---

## Step 11: Verify Nginx

Open browser:

```text
http://<target-public-ip>
```

Nginx default page should appear.

---

## Step 12: Create Ansible Role

Generate role structure:

```bash
ansible-galaxy role init kubernetes
```

View generated files:

```bash
ls -ltr kubernetes/
```

Expected structure:

```text
defaults/
files/
handlers/
meta/
tasks/
templates/
tests/
vars/
README.md
```

---

## Project Outcomes

* Configured Ansible Control Node
* Established SSH Key Authentication
* Created Inventory File
* Executed Ad-Hoc Commands
* Automated Nginx Installation
* Created Reusable Ansible Role Structure
* Managed AWS EC2 Infrastructure Using Ansible


