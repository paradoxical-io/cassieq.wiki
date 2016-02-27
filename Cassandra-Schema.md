# Current Schema

The current schema can always be found [here](https://github.com/paradoxical-io/cassieq/blob/master/db/scripts)

Schemas are versioned, and later versions of CassieQ may provide migrations to update the schema.  CassieQ creates an automatic `db_version` table to track these migrations, so future cql bootstrapping will apply the specified migrations.