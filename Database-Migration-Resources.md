## Copying a database

<code>pg_dump <em>dbname</em> > <em>filename</em> -U <em>username</em></code> 

## Restoring a Database

Create an empty database before restoring.

<code>psql <em>dbname</em> < <em>filename</em> -U <em>username</em></code> 

## Copy between databases on different servers

<code>PGPASSWORD=‘xxx' pg_dump -c -h localhost -U <em>username1</em>  <em>dbname</em> | PGPASSWORD=‘xxx' psql -h aitg.disability.illinois.edu -U <em>username1</em>  <em>dbname</em> </code>


## References
1. [Chapter 24. Backup and Restore](https://www.postgresql.org/docs/9.4/backup.html)
1. [PostgreSQL Copy Database Made Easy](https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-copy-database/)