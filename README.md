# Configuration-Management-Systems-Miniproject

This is the repository for our miniproject on the configuration management systems course.

By Elias Harju and Vesa Myllylä

## Project

- The idea of our project is to create a simple webserver with some security features, all automated with Ansible.

- The Project is done on a local machine over localhost ssh.

<img width="591" height="826" alt="image" src="https://github.com/user-attachments/assets/8f2246c1-8490-44d9-b582-8da419e01743" />

- In the first phase we downloaded a fresh Debian virtual machine and later Ansible on the machine.

```linux

sudo apt-get update

sudo apt-get install ansible

cd

mkdir ansible/

cd ansible/

micro hosts.ini
```

- In the second phase we automated signing into a sudo account over SSH.

```linux
ssh-keygen

ssh-copy-id localhost

```

- In the third phase we automated security with Ansible.

```yaml

```

- In the fourth phase we added some extra functionalities if there was time.

```yaml

```
