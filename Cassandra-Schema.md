# Current Schema

The current schema can always be found [here](https://github.com/paradoxical-io/cassieq/blob/master/db/scripts)

Schemas are versioned, and later versions of CassieQ may provide migrations to update the schema.  CassieQ creates an automatic `db_version` table to track these migrations, so future cql bootstrapping will apply the specified migrations.

To upgrade your schema you can use the `setup_db` command on your existing keyspace. All tables will be migrated. If you have never setup a cassieq db, new tables will be auto created

```
$ docker run -it paradoxical/cassieq setup-db
argument -k/--keyspace is required
usage: setup-db -i IP [-u USERNAME] [-p PASSWORD] [--dontCreateKeyspace] -k KEYSPACE [--port PORT] [--recreate] [-h]

Initializes the cassandra database

optional arguments:
  -i IP, --ip IP         Cassandra cluster IP
  -u USERNAME, --userName USERNAME
                         Cassandra DB user name (default: guest)
  -p PASSWORD, --password PASSWORD
                         Cassandra DB password (default: guest)
  --dontCreateKeyspace   Use to disable keyspace creation (default: true)
  -k KEYSPACE, --keyspace KEYSPACE
                         the keyspace to create
  --port PORT            The port to connect to cassandra on (default: 9042)
  --recreate             Whether or not to recreate the keyspace (default: false)
  -h, --help             show this help message and exit
```