## Copying a database

<code>pg_dump <em>dbname</em> > <em>filename</em> -U <em>username</em></code> 

## Restoring a Database

Create an empty database before restoring.

<code>psql <em>dbname</em> < <em>filename</em> -U <em>username</em></code> 

## Copy between databases

<code>pg_dump -h <em>host1</em> <em>dbname</em> -U <em>username1</em> | psql -h <em>host2</em> <em>dbname</em> -U <em>username2</em></code> 

## References
1. [Chapter 24. Backup and Restore](https://www.postgresql.org/docs/9.4/backup.html)
1. [PostgreSQL Copy Database Made Easy](https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-copy-database/)