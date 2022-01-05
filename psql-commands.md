## From linux shell:
`sudo -u postgres psql` - connect to database locally with user 'postgres'

`psql -d <db_name> -U <user_name>` - connect to database 'db_name' locally with user 'postgres'
## From psql shell:
`\q` - quit from psql shell

`\l` - list all databases

`\du` - list of database users

`create database <db_name>;` - create the database with name 'db_name'

`create user <user_name>;` - create the user with name 'user_name'

`\password <user_name>` - create password for user 'user_name'

`drop database <db_name>` - delete database

`drop user <user_name>` - delete user

`GRANT ALL PRIVILEGES ON DATABASE <db_name> TO <user_name>;` - grant all privileges on the database 'db_name' for user 'user_name'

`GRANT CONNECT ON DATABASE <db_name> TO <user_name>;` - grant CONNECT to the database 'db_name' for user 'user_name'

`GRANT USAGE ON SCHEMA <schema_name> TO <user_name>;` - grant USAGE on schema 'schema_name' for user 'user_name'

`GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA <schema_name> TO <user_name>;` - grant on all tables for DML statements: SELECT, INSERT, UPDATE, DELETE in the schema 'schema_name' for user 'user_name'

`GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA <schema_name> TO <user_name>;` - grant all privileges on all tables in the schema 'schema_name' for user 'user_name'

`GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA <schema_name> TO <user_name>;` - grant all privileges on all sequences in the schema 'schema_name' for user 'user_name'

`ALTER USER <user_name> CREATEDB;` - grant permission to create database for user 'user_name'

`ALTER USER <user_name> WITH SUPERUSER;` - make a superuser for user 'user_name'

`ALTER USER <user_name> WITH NOSUPERUSER;` - remove superuser status from user 'user_name'