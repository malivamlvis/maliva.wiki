# Pre-requisite
A machine with RedHat/CentOS 8 linux installed.

## Install and Configure PostgreSQL-9.6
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
### Initialize the database
```bash
sudo /usr/pgsql-9.6/bin/postgresql96-setup initdb
```
### Start PostgreSQL
```bash
sudo systemctl start postgresql-9.6
```
### Init password for linux user postgres
```bash
sudo passwd postgres
# e.g., maliva
```
### Change password for DB user postgres
```bash
su - postgres
# password: maliva
psql -d postgres
postgres=# ALTER USER postgres PASSWORD 'maliva';
postgres=# \q
```
### Change authentication methods to md5
```bash
vi /var/lib/pgsql/9.6/data/pg_hba.conf
```
Modify the content to be consistent with the following:
```bash
# "local" is for Unix domain socket connections only
# local user no authentication
local   all             all                                trust
# IPv4 local connections:
host    all             all             0.0.0.0/0          md5
# IPv6 local connections:
host    all             all             ::1/128            md5
```
### Configure Memory for PostgreSQL
```bash
vi /var/lib/pgsql/9.6/data/postgresql.conf
```
Change the following two variables' values to be consistent with your environment (here we assume the machine has 1GB RAM)
```bash
# Data Cache, should be 1/4 of total RAM
shared_buffers = 256MB                   # min 128kB

# Memory for creating indexes
maintenance_work_mem = 512MB             # min 1MB
```
### Exit linux user postgres
```bash
exit
```

## Install and Configure `pg_hint_plan`
Note: `pg_hint_plan` is a free extension module for PostgreSQL to support query hints. For more information, refer to [pghintplan.osdn.jp](http://pghintplan.osdn.jp/)
### Download `pg_hint_plan` package (here we assume PostgreSQL-9.6 and RedHat 8 Linux)
```bash
curl -LJO https://github.com/malivamlvis/maliva/raw/main/install/pg_hint_plan96-1.2.7-1.el7.x86_64.rpm
``` 
### Install `pg_hint_plan`
```bash
sudo rpm -ivh pg_hint_plan96-1.2.7-1.el7.x86_64.rpm
```
### Configure PostgreSQL to preload `pg_hint_plan`
```bash
su - postgres
# password: maliva
vi /var/lib/pgsql/9.6/data/postgresql.conf
```
Change the value of variable `shared_preload_libraries`
```bash
shared_preload_libraries = 'pg_hint_plan'
```
### Exit linux user postgres
```bash
exit
```
### Restart PosgreSQL
```bash
sudo systemctl restart postgresql-9.6
```