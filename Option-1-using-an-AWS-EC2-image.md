# 0. Pre-requisite

An AWS account.

# 1. Create an instance from image

Go to `aws.amazon.com` --> Sign In to the Console --> `Services` --> `EC2` --> `Instances` --> `Launch instances`;

In `Step 1: Choose an Amazon Machine Image (AMI)` --> search `maliva-tutorial-new` in `Community AMIs` --> select it;

In `Step 2: Choose Instance Type` --> select `t2.medium`;

For other steps, you can leave them as default.

After launching the instance, you should be able to connect to it through terminal using user `ec2-user`;

# 2. Start PostgreSQL

```bash
sudo systemctl start postgresql-9.6
```
Then you can `psql` to PostgreSQL.
```bash
psql -d nyc -U postgres
```
And see the NYC Taxi data.
```sql
nyc=# \dt
           List of relations
 Schema |   Name    | Type  |  Owner   
--------+-----------+-------+----------
 public | nyc_1500k | table | postgres
 public | nyc_15m   | table | postgres
 public | nyc_600k  | table | postgres
(3 rows)

```
Where the table `nyc_15m` stores one month (January, 2010) data of the NYC Taxi Yellow Trip data.

***

The codebase is under `~/maliva/` directory.

_**Congratulations! You have done all the preparations to run `Maliva`!**_

Please go back to [Home](https://github.com/malivamlvis/maliva/wiki) to continue from `2 Run Maliva prototype`.