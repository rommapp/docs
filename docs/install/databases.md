---
title: Databases
description: Supported database drivers
---

# Databases

RomM uses SQLAlchemy + Alembic for persistence. Three drivers are supported, so pick based on what you already run.

| Driver                   | `ROMM_DB_DRIVER` | Image         | Default port | Notes                                          |
| ------------------------ | ---------------- | ------------- | ------------ | ---------------------------------------------- |
| **PostgreSQL** (default) | `postgresql`     | `postgres:19` | `5432`       | What the reference compose uses.               |
| **MariaDB**              | `mariadb`        | `mariadb:11`  | `3306`       | Used when `ROMM_DB_DRIVER` is unset.           |
| **MySQL**                | `mysql`          | `mysql:8`     | `3306`       | Largely interchangeable with MariaDB for RomM. |

<!-- prettier-ignore -->
!!! warning "Changing drivers starts an empty database"
    If you already run on MariaDB or MySQL, keep your existing database service and settings, because data is not copied between database servers.

## Minimum versions

RomM needs **MariaDB 10.11** or newer, or **MySQL 8.0.17** or newer. On an older server it stops before running migrations and logs the version it found, so upgrade the database server and start RomM again. MariaDB 10.11 is the oldest LTS release still receiving fixes.

**PostgreSQL 16** or newer is supported, and **19** is recommended. The PostgreSQL version isn't checked at startup, so an older server isn't rejected, but it is unsupported.

## PostgreSQL

This is what the [reference Compose](../getting-started/quick-start.md) sets up, and it needs no extra config beyond filling in the passwords.

```yaml
services:
    romm:
        environment:
            - ROMM_DB_DRIVER=postgresql
            - DB_HOST=romm-db
            - DB_PORT=5432
    romm-db:
        image: postgres:19
        environment:
            - POSTGRES_DB=romm
            - POSTGRES_USER=romm-user
            - POSTGRES_PASSWORD=<same-as-DB_PASSWD>
        volumes:
            - pg_data:/var/lib/postgresql
        healthcheck:
            test:
                [
                    "CMD",
                    "pg_isready",
                    "-h",
                    "127.0.0.1",
                    "-U",
                    "romm-user",
                    "-d",
                    "romm",
                ]
            interval: 10s
            timeout: 5s
            retries: 5
```

A new PostgreSQL major version can't open an older version's data directory, so don't change the image's major version on an existing install without migrating the data first.

## MariaDB

```yaml
services:
    romm:
        environment:
            - ROMM_DB_DRIVER=mariadb
            - DB_PORT=3306
            - DB_HOST=romm-db
    romm-db:
        image: mariadb:11
        environment:
            - MARIADB_ROOT_PASSWORD=<separate-strong-password>
            - MARIADB_DATABASE=romm
            - MARIADB_USER=romm-user
            - MARIADB_PASSWORD=<same-as-DB_PASSWD>
        volumes:
            - mysql_data:/var/lib/mysql
        healthcheck:
            test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
            start_period: 30s
            interval: 10s
            timeout: 5s
            retries: 5
```

## MySQL

The compose is the same as for MariaDB, with a different image and healthcheck:

```yaml
services:
    romm:
        environment:
            - ROMM_DB_DRIVER=mysql
            - DB_PORT=3306
    romm-db:
        image: mysql:8
        environment:
            - MYSQL_ROOT_PASSWORD=<separate-strong-password>
            - MYSQL_DATABASE=romm
            - MYSQL_USER=romm-user
            - MYSQL_PASSWORD=<same-as-DB_PASSWD>
        volumes:
            - mysql_data:/var/lib/mysql
        healthcheck:
            test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
            interval: 10s
            timeout: 5s
            retries: 5
```

## Binary logging and trigger privileges

RomM's migrations create triggers on the `roms` table. MariaDB refuses trigger DDL when binary logging is enabled and the connecting user lacks `SUPER`, so the container aborts during startup with:

```text
sqlalchemy.exc.OperationalError: (mariadb.OperationalError) You do not have the SUPER
privilege and binary logging is enabled (you *might* want to use the less safe
log_bin_trust_function_creators variable)
ERROR:    [RomM][init] Failed to run database migrations
```

This mainly affects external or managed database servers, where binary logging is commonly enabled on hardened or replicated instances. The `mariadb:11` container above is not affected out of the box, and neither is MySQL 8.0.22 or newer, which no longer requires `SUPER` for trigger DDL.

Both fixes below have to be applied by an admin or root database user rather than the RomM user. The quickest one sets the global flag, though it is lost when the database restarts:

```sql
SET GLOBAL log_bin_trust_function_creators = 1;
```

To make it survive a restart, add it under `[mysqld]` in the server's option file and restart the database (see [Configuring MariaDB with option files](https://mariadb.com/docs/server/server-management/install-and-upgrade-mariadb/configuring-mariadb/configuring-mariadb-with-option-files)). That file is usually `my.cnf`, or `custom.cnf` under `/config` on the linuxserver image:

```cnf
[mysqld]
log_bin_trust_function_creators = 1
```

Alternatively, grant `SUPER` to the RomM user itself:

```sql
GRANT SUPER ON *.* TO 'romm-user'@'%';
```

Restart RomM once the change is in place. A migration that failed this way is safe to re-run, and it picks up from wherever it stopped.

## Connection pooling

Database connections are pooled and discarded after `DB_POOL_RECYCLE_SECONDS` (default `300`). Without it, a quiet instance eventually hands out a connection the database already closed for being idle. Keep this below whatever idle timeout sits in front of your database: MySQL/MariaDB's `wait_timeout`, a provider's cap, or a proxy in between. `-1` disables recycling entirely, which is only a good idea if you're certain nothing is closing idle connections.

```yaml
environment:
    - DB_POOL_RECYCLE_SECONDS=180 # a proxy in front drops idle connections at 240s
```

## Extra connection parameters

`DB_QUERY_JSON` takes a JSON blob of extra parameters appended to the connection string, e.g. for enabling TLS to an external DB, a longer connection timeout, or a non-default port:

```yaml
environment:
  - DB_QUERY_JSON={"ssl": "true", "connect_timeout": "5"}
```

The parameter names it accepts depend on the Python driver behind `ROMM_DB_DRIVER`: psycopg for `postgresql`, MariaDB Connector/Python for `mariadb` and PyMySQL for `mysql`.
