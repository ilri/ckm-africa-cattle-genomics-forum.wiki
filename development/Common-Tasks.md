## Basic Steps

These are the basic steps we'll take every time we want to start up our Docker containers:

1. Open your terminal: `Ctrl+Alt+T`
2. Go to Project root directory: `cd ~/Projects/wordpress/acgf`
3. Start up the VM: `docker-compose up`


## Export Database

After finishing up work that affects you database, i.e. a plugin installation, be sure to always export your database to the `_db` folder using the following steps:

1. Go through the [Basic Steps](Common-Tasks#basic-steps) above.
2. Run the following command, `docker exec name-of-mysql-container mysqldump -uroot -proot wordpress > _db/acgf_db.sql`
3. Compress the database to save space, `tar -zcvf _db/acgf_db.sql.tar.gz _db/acgf_db.sql`

**Note:** `name-of-mysql-container` can be  found by issuing the command `docker ps`.

## Import Drupal Database

1. Go through the [Basic Steps](Common-Tasks#basic-steps) above.
2. Pull the new commit, `git pull origin branch-name`.
3. Decompress the database file, `tar -zxvf _db/acgf_db.sql.tar.gz`
4. Import MySQL dump file, `docker exec name-of-mysql-container mysql -uroot -proot wordpress < _db/acgf_db.sql`.
