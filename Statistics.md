## Graphite

CassieQ publishes statistics to graphite and includes 

- 1 minute rate
- 5 minute rate
- 15 minute rate
- count
- p999
- p99
- p98
- p95
- p75
- p50
- mean
- max
- mean_rate

For 

- publish 
- ack
- put

Granular by queue

## Queue size

Queue size is available as a direct endpoint in the API.

## Kibana json

CassieQ has a basic kibana json dashboard file available in our [root source tree](https://github.com/paradoxical-io/cassieq/blob/master/defaults/graphana-cassieq-stats.json)