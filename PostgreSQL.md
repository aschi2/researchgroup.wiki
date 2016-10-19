#PostgreSQL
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

