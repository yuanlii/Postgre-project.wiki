### Install & Uninstall Guide
- [install guide](https://www.datacamp.com/community/tutorials/installing-postgresql-windows-macosx)
- [installation guide](http://www.postgresqltutorial.com/install-postgresql/)
- uninstall PostgreSQL - [link](https://postgresapp.com/documentation/remove.html)

Below main tutorial 参考 - [link](https://www.codementor.io/engineerapart/getting-started-with-postgresql-on-mac-osx-are8jcopb)
### Configuration (Step by Step)
#### 1. install PostgreSQL using homebrew
```
$ brew install postgresql
```

#### 2. start postgreSQL server (important!)
```
$ pg_ctl -D /usr/local/var/postgres start
```
can also stop server manually by using this command:
```
$ pg_ctl -D /usr/local/var/postgres stop
```

#### 3. configure postgre 
Each time to enter postgre shell need to type in the following in shell:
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
![img](https://github.com/yuanlii/Postgre_project/blob/master/img/Screen%20Shot%202019-06-26%20at%2022.33.26.png)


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

### Database commands
specify user when do further database configuration:
```
psql postgres -U patrick 
```
当user specified之后，变成postgres => ...
```
Yuanlii:PostgreSQL liyuan$ psql postgres -U yuanlii
psql (11.3)
Type "help" for help.
```
在specify users之后，同理也可以做create db等functions
```
postgres=> CREATE DATABASE sample_db_2;
CREATE DATABASE
```
Can grant privileges to user, using the following commands:
```
postgres=> GRANT ALL PRIVILEGES ON DATABASE super_awesome_application TO patrick;
```
some of the common commands:
- \list: lists all the databases in Postgres
- \connect: connect to a specific database
- \dt: list the tables in the currently connected database
- \q: quit

alter database by using ALTER DATABASE ...
```
postgres=> ALTER DATABASE sample_db_2 RENAME TO sample_db_3;
```
[ALTER DATABASE documentation](https://www.postgresql.org/docs/9.5/sql-alterdatabase.html)

Now that we have created our user, created a database, and given the user permissions to use the database.

### PostgreSQL GUI
双击application 里的图标launch

1. pgAdmin (https://www.pgadmin.org/) -- 最常用
[link](https://www.postgresql.org/ftp/pgadmin/pgadmin4/v4.8/macos/) to download
To get started with pgAdmin, simply:
- Download it at https://www.pgadmin.org/download/macos4.php
- Double-click the downloaded disc image (DMG) file in your Downloads folder
- Drag the pgAdmin 4 app to your Applications folder
- Find pgAdmin in Launchpad and launch the app.

Problem: after opening pgAdmin in web, fail to load database via server with error message "FATAL: role "postgres" does not exist"

解法：
If you installed Postgres from homebrew then you need to run /usr/local/opt/postgres/bin/createuser -s postgres in your terminal => 这样才能create 一个role叫做postgres, 作为superuser 
![图](https://github.com/yuanlii/Postgre_project/blob/master/img/create_superUser.png)
--> 但是这样可能有两个superuser存在，可以吗？ 事实证明OK!

#### Connect to local database via server: 
- used to create new server in GUI

To connect to your local database:
- Right-click on ‘Servers’ and select Create => Server
- Give it an easy to remember name and uncheck the “Connect Now” box
- For server address, enter localhost
- You can leave the default values entered in the boxes
- If you changed the postgres user password above, enter it in the password box
![图](https://github.com/yuanlii/Postgre_project/blob/master/img/Screen%20Shot%202019-06-27%20at%2000.06.21.png)
- Click ‘Save’ to save it
- Your new server will appear in the list of servers
- Click your new server and enter the password one more time to connect

You’re done! - [source tutorial](https://www.codementor.io/engineerapart/getting-started-with-postgresql-on-mac-osx-are8jcopb)

2. Postico (https://eggerapps.at/postico/)
3. Navicat (https://www.navicat.com/products/navicat-for-postgresql)

Other reference:
- [PostgreSQL and PostGIS installation in Mac OS](https://medium.com/@Umesh_Kafle/postgresql-and-postgis-installation-in-mac-os-87fa98a6814d)

