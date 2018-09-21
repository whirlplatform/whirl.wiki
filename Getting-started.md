# Getting started

```sql
CREATE ROLE whirl WITH LOGIN PASSWORD 'password';
CREATE DATABASE whirl OWNER whirl;
-- connect to whirl database
CREATE SCHEMA AUTHORIZATION whirl;
GRANT ALL PRIVILEGES ON whirl TO whirl;
```
