### Install & Uninstall Guide
- [install guide](https://www.datacamp.com/community/tutorials/installing-postgresql-windows-macosx)
- [installation guide](http://www.postgresqltutorial.com/install-postgresql/)
- uninstall PostgreSQL - [link](https://postgresapp.com/documentation/remove.html)

### Configuration (Step by Step)
#### 1. install PostgreSQL using homebrew
```
$ brew install postgresql
```

#### 2. start postgreSQL server (important!)
```
$ pg_ctl -D /usr/local/var/postgres start
```

#### 3. configure postgre | enter postgre shell
```
$ psql postgres
```
examples of some commands:
see what users are installed:
```
postgres=# \du
```
- use below to quite postgres command line:
```
postgres=# \q
```

#### 4. Create Role (user)
```
postgres=# CREATE ROLE patrick WITH LOGIN PASSWORD 'Getting started'; 
postgres=# \du
```
documentation for create role - [link](https://www.postgresql.org/docs/9.5/sql-createrole.html)
- can set password, permission, valid period, etc.
- can specify abilities of users, eg., create db
```
createuser patrick --createdb
```

#### 5. Add permission to user
```
postgres=# ALTER ROLE patrick CREATEDB; 
postgres=# \du 
postgres=# \q # quits
```

So far, postgre basic configuration & settings has finished!

