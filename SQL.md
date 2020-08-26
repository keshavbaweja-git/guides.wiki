### Postgres
```
## Alter a column data type from time to timestamp
alter table <table-name> alter column <column-name> type timestamp without time zone using date('20200825') + <column-name>
```