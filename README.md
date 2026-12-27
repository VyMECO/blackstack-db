# BlackStack DB

This gem has been designed as a part of the **BlackStack** framework.

It provides modules for a simple database connections and get a [Sequel](https://sequel.jeremyevans.net/) database object.

I ran tests on:

- Ubuntu 18.04,
- Ubuntu 20.04.

Email to me if you want to collaborate.

**Outline**

1. [Installation](#1-installation)
2. [Connecting PostgreSQL](#2-connecting-postgresql)
3. [Connecting CockroachDB](#3-connecting-cockroachdb)
4. [Disconnecting](#4-disconnecting)

## 1. Installation

```
gem install blackstack-db
```

## 2. Connecting PostgreSQL

The `connect` method returns a [Sequel](https://sequel.jeremyevans.net/) database object.

Refer to [this document](https://sequel.jeremyevans.net/rdoc/files/doc/opening_databases_rdoc.html) to know how to handle a Sequel connection.

```ruby
require 'blackstack-db'

# DB ACCESS - KEEP IT SECRET
# Set the connection parameters for your PostgreSQL server.
# These defaults can be run against a local PostgreSQL server:
#   createdb readme_audit
#   psql -d readme_audit -c 'CREATE EXTENSION IF NOT EXISTS "uuid-ossp";'
#   export PGDATABASE=readme_audit
BlackStack::PostgreSQL::set_db_params({ 
  :db_url => ENV.fetch('PGHOST', '127.0.0.1'), # hostname or IP address
  :db_port => ENV.fetch('PGPORT', '5432'), 
  :db_name => ENV.fetch('PGDATABASE', 'postgres'), 
  :db_user => ENV.fetch('PGUSER', 'postgres'), 
  :db_password => ENV.fetch('PGPASSWORD', ''), # use '' when no password is required
  :max_connections => 20, # optional, sets Sequel connection pool size
})

DB = BlackStack::PostgreSQL.connect

p now
p guid
```

`guid` calls `uuid_generate_v4()`, which requires the `uuid-ossp` extension in PostgreSQL.

## 3. Connecting CockroachDB

The `connect` method returns a [Sequel](https://sequel.jeremyevans.net/) database object.

Refer to [this document](https://sequel.jeremyevans.net/rdoc/files/doc/opening_databases_rdoc.html) to know how to handle a Sequel connection.

```ruby
require 'blackstack-db'

# DB ACCESS - KEEP IT SECRET
# 
# For running a CockroachDB instance in your local computer:
# - cockroach start-single-node --insecure
# 
# Either you use a local (demo) database, or a cloud (serverless) database, always find a connection string like this:
# - postgresql://demo:demo7343@127.0.0.1:26257/movr?sslmode=require
# - postgresql://root@dev1:26257/defaultdb?sslmode=disable
# Then, map the parameters of such a connection string here.
# 
BlackStack::CRDB::set_db_params({ 
  :db_url => ENV.fetch('CRDB_HOST', '127.0.0.1'), # hostname or IP address
  :db_cluster => ENV['CRDB_CLUSTER'], # this parameter is optional. Use this when using TYPE_CRDB serverless.
  :db_sslmode => ENV.fetch('CRDB_SSLMODE', 'disable'), # use 'verify-full' for secure connections
  :db_port => ENV.fetch('CRDB_PORT', '26257'), 
  :db_name => ENV.fetch('CRDB_NAME', 'defaultdb'), 
  :db_user => ENV.fetch('CRDB_USER', 'root'), 
  :db_password => ENV.fetch('CRDB_PASSWORD', ''), # use '' when no password is required
})

DB = BlackStack::CRDB.connect

p now
p guid
```

## 4. Disconnecting

`connect` returns a [Sequel](https://sequel.jeremyevans.net/) database object. To close the connection, call `disconnect` on that object. This works for both PostgreSQL and CockroachDB.

```ruby
DB.disconnect
```

## Versioning

We use [SemVer](http://semver.org/) for versioning. For the versions available, see the last [ruby gem](https://rubygems.org/gems/blackstack-db). 

## Authors

* **Leandro Daniel Sardi** - *Initial work* - [LeandroSardi](https://github.com/leandrosardi)

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details


