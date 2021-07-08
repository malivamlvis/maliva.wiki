## Pre-requisite
A machine with RedHat/CentOS 8 linux installed.

## Install PostgreSQL-9.6
### Install the repository RPM:
```bash
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-8-x86_64/pgdg-redhat-repo-latest.noarch.rpm
```
### Disable the built-in PostgreSQL module:
```bash
sudo dnf -qy module disable postgresql
```
### Install PostgreSQL:
```bash
sudo dnf install -y postgresql96-server
```