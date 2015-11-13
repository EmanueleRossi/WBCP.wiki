# PostgreSQL
    CREATE ROLE wbcp LOGIN
        PASSWORD 'test'
        NOSUPERUSER INHERIT NOCREATEDB NOCREATEROLE NOREPLICATION;
     
    CREATE DATABASE "WBCP"
        WITH OWNER = wbcp
        ENCODING = 'UTF8'
        TABLESPACE = pg_default
        LC_COLLATE = 'it_IT.utf8'
        LC_CTYPE = 'it_IT.utf8'
        CONNECTION LIMIT = -1
	TEMPLATE template0;
