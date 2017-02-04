# Setting up data

1. Go into mimic postgres folder
2. make mimic datadir="/path/to/data/"
3. Open postgres
    * GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA mimiciii TO mimic_user;
4. pip install sqlalchemy

# Set up RDS
set up an amazon RDS server. The micro server should be fine if you trim the "NOTEEVENT" and "CHARTEVENT" csvs out. These two datasets are very large. Can be added onto db at future date. They are also vague and may not be very useful.

* connect to RDS: psql --host=mimicdatastore.clrx63vn5tnv.us-west-2.rds.amazonaws.com --port=5432 --username=jcrowe dbname=postgres --password

# Dump database

1. pg_dump -Fc -v -h [endpoint of instance] -U [master username] [database] > [database].dump
2. pg_restore -v -h [endpoint of instance] -U [master username] -d [new database name] [database].dump


### Resources
* http://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/PostgreSQL.Procedural.Importing.html
