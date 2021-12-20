# 0. Pre-requisite

A machine with RedHat/CentOS 8 linux installed.

_**Note: All the following steps have been tested on an AWS EC2 `t2.medium` virtual machine created using `Red Hat Enterprise Linux 8 (HVM), SSD Volume Type` image with 20 GB volume disk. We highly recommend you to use the same machine to follow the tutorial. Otherwise, accomendation of the following steps are expected.**_

# 1. Install and Configure PostgreSQL-9.6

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
Change the following two variables' values to be consistent with your environment (here we assume the machine has 4GB RAM)
```bash
# Data Cache, should be 1/4 of total RAM
shared_buffers = 1GB                   # min 128kB

# Memory for creating indexes
maintenance_work_mem = 512MB             # min 1MB
```
### Exit linux user postgres
```bash
exit
```

# 2. Install and Configure `pg_hint_plan`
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

# 3. Prepare NYC Taxi Data

### Download `yellow_trip` NYC Taxi data
Note: here we only download one month (2010-Jan) data for our tutorial purpose. For more data, refer to [nyc-taxi-data](https://github.com/toddwschneider/nyc-taxi-data).
```bash
curl -LJO https://s3.amazonaws.com/nyc-tlc/trip+data/yellow_tripdata_2010-01.csv
```
This took me 3 minutes to download.
### Load `yellow_trip` NYC Taxi data
#### Create `nyc` database
```bash
psql -d postgres -U postgres

postgres=# create database nyc;

postgres=# \q
```
#### Create staging table
Enter `psql`
```bash
psql -d nyc -U postgres
```
Create table:
```sql
CREATE TABLE yellow_tripdata_staging (
  id bigserial primary key,
  vendor_id text,
  tpep_pickup_datetime text,
  tpep_dropoff_datetime text,
  passenger_count text,
  trip_distance text,
  pickup_longitude numeric,
  pickup_latitude numeric,
  rate_code_id text,
  store_and_fwd_flag text,
  dropoff_longitude numeric,
  dropoff_latitude numeric,
  payment_type text,
  fare_amount text,
  extra text,
  mta_tax text,
  tip_amount text,
  tolls_amount text,
  improvement_surcharge text,
  total_amount text,
  pickup_location_id text,
  dropoff_location_id text,
  congestion_surcharge text,
  junk1 text,
  junk2 text
);
```
Exit `psql`:
```bash
nyc=# \q
```
#### Load staging data
Assume the csv file downloaded is located `/home/ec2-user/yellow_tripdata_2010-01.csv`
```bash
sed $'s/\r$//' /home/ec2-user/yellow_tripdata_2010-01.csv | sed '/^$/d' | psql -U postgres -d nyc -c "COPY yellow_tripdata_staging (vendor_id,tpep_pickup_datetime,tpep_dropoff_datetime,passenger_count,trip_distance,pickup_longitude,pickup_latitude,rate_code_id,store_and_fwd_flag,dropoff_longitude,dropoff_latitude,payment_type,fare_amount,extra,mta_tax,tip_amount,tolls_amount,total_amount) FROM stdin CSV HEADER;"
```
This took me 3 minutes to load.

#### Prepare interesting table and indexes
Enter `psql`
```bash
psql -d nyc -U postgres
```
Create table, populate data and create indexes:
```sql
-- nyc_15m
CREATE TABLE nyc_15m (
  id bigint primary key,
  pickup_datetime timestamp,
  dropoff_datetime timestamp,
  passenger_count int,
  trip_distance numeric,
  pickup_coordinates point,
  dropoff_coordinates point,
  payment_type text,
  fare_amount numeric,
  extra numeric,
  mta_tax numeric,
  tip_amount numeric,
  tolls_amount numeric,
  improvement_surcharge numeric,
  total_amount numeric
);

-- populate data to nyc_15m
INSERT INTO nyc_15m SELECT id, tpep_pickup_datetime::timestamp, tpep_dropoff_datetime::timestamp, passenger_count::integer, trip_distance::numeric, POINT(pickup_longitude, pickup_latitude), POINT(dropoff_longitude, dropoff_latitude), payment_type, fare_amount::numeric, extra::numeric, mta_tax::numeric, tip_amount::numeric, tolls_amount::numeric, improvement_surcharge::numeric, total_amount::numeric FROM yellow_tripdata_staging;

-- create btree on pickup_datetime
CREATE INDEX idx_nyc_15m_pickup_datetime ON nyc_15m USING BTREE (pickup_datetime);

-- create btree on trip_distance
CREATE INDEX idx_nyc_15m_trip_distance ON nyc_15m USING BTREE (trip_distance);

-- create rtree on pickup_coordinates
CREATE INDEX idx_nyc_15m_pickup_coordinates ON nyc_15m USING RTREE (pickup_coordinates);
```

# 4. Prepare Codebase and Python 3 environment
### Clone the codebase
#### Install git
```bash
sudo dnf install git
```
#### Clone the Github repo
```bash
git clone https://github.com/malivamlvis/maliva.git
```
### Prepare Python 3 environment
#### Create the Virtual Environment (Venv)
```bash
cd maliva
python3 -m venv venv
```
#### Activate the Virtual Environment
```bash
source venv/bin/activate
```
#### Install dependencies using `requirements.txt` file
```bash
pip install -r requirements.txt --no-cache-dir
```

***

_**Congratulations! You have done all the preparations to run `Maliva`!**_

Please go back to [Home](https://github.com/malivamlvis/maliva/wiki) to continue from `2 Run Maliva prototype`.