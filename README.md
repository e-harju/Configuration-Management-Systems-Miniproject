# Configuration-Management-Systems-Miniproject

This is the repository for our miniproject on the configuration management systems course

By Elias Harju and Vesa Myllylä

## Project

- The idea of our project is to create a simple webserver with some security features, all automated with Ansible

- The Project is done on a local machine over localhost ssh

<img width="591" height="826" alt="image" src="https://github.com/user-attachments/assets/8f2246c1-8490-44d9-b582-8da419e01743" />

### In the first phase we automated signing into a sudo account over SSH

```linux
ssh-keygen

ssh-copy-id localhost
```

<img width="721" height="225" alt="image" src="https://github.com/user-attachments/assets/7dfa703b-efa0-4612-aac4-98d0d23d8a12" />

### In the second phase we downloaded a fresh Debian virtual machine and later Ansible on the machine

```linux
sudo apt-get update

sudo apt-get install ansible

cd

mkdir ansible/

cd ansible/

micro hosts.ini
```

- Added localhost and added variables to remove python warnings

<img width="715" height="451" alt="image" src="https://github.com/user-attachments/assets/9055affb-a98f-4c1c-b877-756733269a3d" />

- Added ansible.cfg

```linux
micro ansible.cfg
```

- Added the following into the file for convenience so we didn't have to type "-i hosts.ini" everytime

<img width="725" height="92" alt="image" src="https://github.com/user-attachments/assets/43e5aead-a178-4ab4-bb13-2493c1729f33" />

- Everything so far works

<img width="565" height="57" alt="image" src="https://github.com/user-attachments/assets/f6eb83cb-add8-4e1b-9c68-290292f32866" />

- Created a role

```linux
mkdir -p roles/project/tasks

micro roles/project/tasks/main.yml
```

### In the third phase we automated security with Ansible

- Created option to login without sudo password

<img width="746" height="332" alt="image" src="https://github.com/user-attachments/assets/a6acfe99-8d7f-474e-8309-748b86d56444" />

<img width="1167" height="427" alt="image" src="https://github.com/user-attachments/assets/3bf723e6-2372-4248-8492-9387509fff75" />

- Automated creation and enabling ufw, allowing SSH and HTTP traffic

- Created the directory for ufw

```linux
cd ansible/roles/

mkdir -p ufw/tasks

micro ufw/tasks/main.yml
```

- Wrote this to main.yml

<img width="283" height="441" alt="image" src="https://github.com/user-attachments/assets/7344910a-a65a-4bbc-a845-411743e1146a" />

- Added this to site.yml

<img width="708" height="157" alt="image" src="https://github.com/user-attachments/assets/e60f5e5e-80f3-4db0-a168-0bcfc46ab39e" />

- It worked twice

<img width="1917" height="650" alt="image" src="https://github.com/user-attachments/assets/b43df822-69ad-4952-a8bb-0c5effb63493" />

<img width="1917" height="656" alt="image" src="https://github.com/user-attachments/assets/f3099e1b-876b-4e9d-99d4-482745d11b94" />

### In the fourth phase we added Apache2 webserver

- Created the Apache directory

```linux
cd ansible/roles/

mkdir -p apache/tasks/

micro apache/tasks/main.yml
```

- Added another role to site.yml

<img width="157" height="117" alt="image" src="https://github.com/user-attachments/assets/8c634d97-73e8-4eeb-97a9-58bd8e2dff23" />

- Wrote the YAML file and added some basic HTML code to make a website to demonstrate that it works

<img width="390" height="501" alt="image" src="https://github.com/user-attachments/assets/d816f523-c641-4706-9f7b-cd10bf253e9a" />

- Worked all three times

<img width="1905" height="796" alt="image" src="https://github.com/user-attachments/assets/f3ab47d8-c895-4a14-8b66-6af4bf234ecb" />

<img width="1200" height="817" alt="image" src="https://github.com/user-attachments/assets/c2b36620-92dd-4d1b-a944-fac9d2e930ba" />

<img width="1902" height="827" alt="image" src="https://github.com/user-attachments/assets/a9e64901-0b8b-49fc-b4f8-c8e40bc518cd" />

## Sources

e-harju. https://github.com/e-harju/Configuration-Management-Systems

Tero Karvinen. https://terokarvinen.com/apache-ansible/

Tero Karvinen. https://terokarvinen.com/passwordless-sudo-with-ansible/
