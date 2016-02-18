To get started using CassieQ first pull down the docker container.  

```
docker pull paradoxical/cassieq
```

## Dev mode

If you just want to experiment with the container and don't want to wire up an actual cassandra instance, we have provided a self encapsulated `dev` mode. To run do:

```
docker run -it \
    -p 8080:8080 -p 8081:8081 \
    paradoxical/cassieq dev
```


## Setting up Cassandra

You'll need to have a keyspace and a contact point to hit your cassandra cluster, along with a username and password for credentials.  CassieQ requires specific tables to be set up for message tracking, but can setup all the required tables for you using the `setup-db` command.

```
$ docker run -it paradoxical/cassieq setup-db -i <CASSANDRA_CLUSTER_IP> -k <KEYSPACE> [-u <USER_NAME>] [-p <PASSWORD>]
```

For all the supported options go [here](Setup Database Command)

## Running cassieq

To run cassieq do

```
docker run -it \
    -e KEYSPACE="" \
    -e CONTACT_POINTS="" \
    -e USERNAME="" \
    -e PASSWORD="" \
    -p 8080:8080 -p 8081:8081 \
    paradoxical/cassieq
```

CassieQ opens up 2 ports, 8080 and 8081.  

- 8080 is the public API and should be secured as such
- 8081 is the admin port and should not be made publicly visible

## General env vars

Nested properties are only enabled if the parent is enabled

To enable https check the https page in the side bar for setup env vars

- KEYSPACE - the Cassandra keyspace cassieq is in 
- CONTACT_POINTS
- USERNAME - Cassandra username
- PASSWORD - Cassandra password
- CONSISTENCY_LEVEL - defaults to LOCAL_QUOURUM
- CASSANDRA_PORT - defaults to 9042
- USE_SSL - "true" or "false"
  - SSL_PORT - defaults to 9043
  - DATA_CENTER - uses this data center as a load balancing policy
- USE_METRICS_GRAPHITE - "true" or "false"
  - GRAPHITE_URL 
  - GRAPHITE_PREFIX 
- LOGSTASH_CUSTOM_APP_NAME


    