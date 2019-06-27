- [install guide](https://www.datacamp.com/community/tutorials/installing-postgresql-windows-macosx)

- [installation guide](http://www.postgresqltutorial.com/install-postgresql/)

- uninstall PostgreSQL - [link](https://postgresapp.com/documentation/remove.html)

Step by Step:
1. install PostgreSQL using homebrew
```
$ brew install postgresql
```

2. start postgreSQL server (important!)
```
$ pg_ctl -D /usr/local/var/postgres start
```

3. configure postgre
```
$ psql postgres
```
examples of some commands:
- see what users are installed:
```
postgres=# \du
```
- use below to quite postgres command line:
```
postgres=# \q
```

4. Create Role (user)
```
postgres=# CREATE ROLE patrick WITH LOGIN PASSWORD 'Getting started'; 
postgres=# \du
```

5. Add permission to user
```
postgres=# ALTER ROLE patrick CREATEDB; 
postgres=# \du 
postgres=# \q # quits
```