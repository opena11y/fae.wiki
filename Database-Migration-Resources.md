## Copying a database

<code>pg_dump <em>dbname</em> > <em>filename</em> -U <em>username</em></code> 

## Restoring a Database

Create an empty database before restoring.

<code>psql <em>dbname</em> < <em>filename</em> -U <em>username</em></code> 

## Copy between databases

<code>pg_dump <em>dbname</em> >  -U <em>username</em></code> 

## References
1. [PostgreSQL Copy Database Made Easy](https://www.postgresqltutorial.com/postgresql-tutorial/postgresql-copy-database/)