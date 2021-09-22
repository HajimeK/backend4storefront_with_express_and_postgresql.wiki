# PostgreSQL

## common commands

Common psql commands

```
    open psql: psql postgres
    connect to a database: \c <database_name>
    create a new database: create database <database_name>
    get out of psql: \q
```

# migration

Instructions to install db-migrate

    Install the global package npm install -g db-migrate
    Install the package to the project yarn add db-migrate db-migrate-pg
    Add a database.json reference file in the root of the project. Later, when we are working with multiple databases - this will allow us to specify what database we want to run migrations on. Here is an example database.json, you will just need to change the database names:

{
  "dev": {
    "driver": "pg",
    "host": "127.0.0.1",
    "database": "fantasy_worlds",
    "user": "magical_user",
    "password": "password123"
  },
  "test": {
    "driver": "pg",
    "host": "127.0.0.1",
    "database": "fantasy_worlds_test",
    "user": "test_user",
    "password": "password123"
  }
}

    Create a migration db-migrate create mythical-worlds-table --sql-file
    Add the SQL you need to the up and down sql files
    Bring the migration up db-migrate up
    Bring the migration down db-migrate down


Securing the sensitive data

Store data with pgcrypt in postgreSQL INSERT

Secure data in typescript with hashing and salt.
As simply hashing can be weak for brute attack, adding Salt, an extra string sequence to the beginning or end of a password before hashing, makes it much harder for attackers to decrypt passwords.
Bcrypt is a very common library for password hashing in web apps
