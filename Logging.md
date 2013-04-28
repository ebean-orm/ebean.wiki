From version 3.2 EbeanORM uses SLF4J and the logging has changed significantly.

Use the SLF4J logger settings below to get logging output for SQL statements, Transaction Commit and Rollback events as well as Summary level logging on queries, inserts, updates, deletes.

# SQL and bind values
    <logger name="org.avaje.ebean.SQL" level="TRACE"/>

# Transaction Commit and Rollback events
    <logger name="org.avaje.ebean.TXN" level="TRACE"/>

# Summary level details
    <logger name="org.avaje.ebean.SUM" level="TRACE"/>