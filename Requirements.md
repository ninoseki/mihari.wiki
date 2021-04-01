## Requirements

- Ruby (2.7+ or 3.0+)
- SQLite3 (PostgreSQL or MySQL)

```bash
# For Debian / Ubuntu
apt-get install sqlite3 libsqlite3-dev
```

## Supported platforms & databases

| Name       | Supported versions |
|------------|--------------------|
| PostgreSQL | v12                |
| SQLite     | v3                 |
| MySQL      | v8                 |
| MISP       | v2.4               |
| TheHive    | v3.x & v4.x        |

## Databases

Mihari uses SQLite3 or PostgreSQL/MySQL as a primary database.

You should install an additional gem if you want to use PostgreSQL or MySQL.

### PostgreSQL

```bash
gem install pg
```

### MySQL 

```
gem install mysql2
```
