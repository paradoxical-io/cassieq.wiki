Sometimes its nice to be able to provide a custom config file to override more than just the environment variable exposed values.  

## Generating full config options

Run

```
docker run -it paradoxical/cassieq default-config
```

This will print a default config (it will be _a lot_) to the console. Pipe this to a `configuration.yml` and mount it at  `/data/conf`. The default config can be found [here](Default Configuration).

## Overriding hazelcast configurations

If you are using the default clustering provider (hazelcast) you can configure the clustering options by providing a custom hazelcast config. A full default example can be found at [our defaults folder](https://github.com/paradoxical-io/cassieq/blob/master/defaults/hazelcast-default.xml). Mount this file to the `/data/conf/clustering` and name it `hazelcast.config`