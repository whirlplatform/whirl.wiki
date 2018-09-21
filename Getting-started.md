# Getting started

```sql
CREATE ROLE whirl WITH LOGIN PASSWORD 'password';
CREATE DATABASE whirl OWNER whirl;
GRANT ALL PRIVILEGES ON DATABASE whirl TO whirl;
-- connect to whirl database
CREATE SCHEMA whirl AUTHORIZATION whirl;
```
