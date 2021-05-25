# psql commands
```
# clear screen
\! cls

# List databases with access privileges
\l

# List schemas in current database with access privileges
\dn+

# List default access privileges for schemas in current database
\ddp

# List access privileges for a table
\dp <schema.table>

# List roles
\du

# Change password
\password <user>
alter role <role-name> with password '<password>';

# Create user
create user <user-name> with password '<password>';

# Grant connect
grant connect on database <database-name> to <role-name>;

```