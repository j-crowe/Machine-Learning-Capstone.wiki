# Setting up data

1. Go into mimic postgres folder
2. make mimic datadir="/path/to/data/"
3. Open postgres
    * GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA mimiciii TO mimic_user;
    * GRANT ALL SCHEMA mimiciii TO mimic_user
4. pip install sqlalchemy
