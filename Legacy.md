#PostgreSQL

##Setting up PostgreSQL
###Introduction
PostgreSQL is a powerful object-relational database management system, provided under a flexible BSD-style license.[1] PostgreSQL contains many advanced features, is very fast and standards compliant. 

PostgreSQL has bindings for many programming languages such as C, C++, Python, Java, PHP, Ruby... It can be used to power anything from simple web applications to massive databases with millions of records. 

###Client Installation
If you only wish to connect to an external PostgreSQL server, do not install the main PostgreSQL package, but install the PostgreSQL client package instead. To do this, use the following command 


    sudo apt-get install postgresql-client


you then connect to the server with the following command 


    psql -h server.domain.org database user

After you inserted the password you access PostgreSQL with line commands. You may for instance insert the following 


    SELECT * FROM table WHERE 1;


You exit the connection with 

    \q


###Installation
To install the server locally use the command line and type: 

    sudo apt-get install postgresql postgresql-contrib


This will install the latest version available in your Ubuntu release and the commonly used add-ons for it. 

See "External Links" below for options for getting newer releases. 

###Installing PostGIS, procedural languages, client interfaces, etc

Additional packages contain procedural language runtimes, add-ons like PostGIS, language client interfaces like psycopg2 for Python, etc. You can get a listing with: 


    apt-cache search postgres


###Administration

pgAdmin III is a handy GUI for PostgreSQL, it is essential to beginners. To install it, type at the command line: 


    sudo apt-get install pgadmin3


You may also use the Synaptic package manager from the System>Administration menu to install these packages. 

###Basic Server Setup
To start off, we need to set the password of the PostgreSQL user (role) called "postgres"; we will not be able to access the server externally otherwise. As the local “postgres” Linux user, we are allowed to connect and manipulate the server using the psql command. 

In a terminal, type: 


    sudo -u postgres psql postgres


this connects as a role with same name as the local user, i.e. "postgres", to the database called "postgres" (1st argument to psql). 

Set a password for the "postgres" database role using the command: 

    \password postgres


and give your password when prompted. The password text will be hidden from the console for security purposes. 

Type Control+D or \q to exit the posgreSQL prompt. 

###Create database

To create the first database, which we will call "mydb", simply type: 


    sudo -u postgres createdb mydb

Install Server Instrumentation (for PgAdmin) for Postgresql 8.4 or 9.3

PgAdmin requires the installation of an add-on for full functionality. The "adminpack" addon, which it calls Server Instrumentation, is part of postgresql-contrib, so you must install that package if you haven't already: 


    sudo apt-get install postgresql-contrib


Then to activate the extension, for ""Postgresql 8.4"", run the adminpack.sql script, simply type: 

    sudo -u postgres psql < /usr/share/postgresql/8.4/contrib/adminpack.sql


For "Postgresql 9.3"+ install the adminpack "extension" in the "postgres" database: 

    sudo -u postgres psql
    CREATE EXTENSION adminpack;

##Reading into Database using SQLalchemy
Database Urls

The create_engine() function produces an Engine object based on a URL. These URLs follow RFC-1738, and usually can include username, password, hostname, database name as well as optional keyword arguments for additional configuration. In some cases a file path is accepted, and in others a “data source name” replaces the “host” and “database” portions. The typical form of a database URL is:

    dialect+driver://username:password@host:port/database
Dialect names include the identifying name of the SQLAlchemy dialect, a name such as sqlite, mysql, postgresql, oracle, or mssql. The drivername is the name of the DBAPI to be used to connect to the database using all lowercase letters. If not specified, a “default” DBAPI will be imported if available - this default is typically the most widely known driver available for that backend.

Examples for common connection styles follow below. For a full index of detailed information on all included dialects as well as links to third-party dialects, see Dialects.

PostgreSQL

The PostgreSQL dialect uses psycopg2 as the default DBAPI. pg8000 is also available as a pure-Python substitute:

 default

    engine = create_engine('postgresql://scott:tiger@localhost/mydatabase')

 psycopg2

    engine = create_engine('postgresql+psycopg2://scott:tiger@localhost/mydatabase')

 pg8000

    engine = create_engine('postgresql+pg8000://scott:tiger@localhost/mydatabase')


##More Information/Bibliography
http://docs.sqlalchemy.org/en/latest/dialects/postgresql.html#dialect-postgresql
http://docs.sqlalchemy.org/en/latest/core/engines.html#database-urls
https://help.ubuntu.com/community/PostgreSQL

