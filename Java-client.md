This is the official supported client.

Pull back our java client from maven [![Maven Central](https://img.shields.io/maven-central/v/io.paradoxical/cassieq-client.svg)](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22cassieq-client%22)

```
<dependency>
    <groupId>io.paradoxical</groupId>
     <artifactId>cassieq-client</artifactId>
    <version>${cassieq.client.version}</version>
</dependency>
```

## Create a client


```
CassieqApi client = CassieqApi.createClient(server.getBaseUri().toString(), CassieqCredentials.signedQueryString("..."));
```

The signed query string can be generated from the admin api

## Create a queue

```
final QueueName queueName = QueueName.valueOf("your-queue");

client.createQueue(testAccountName, new QueueCreateOptions(queueName)).execute();
```

## Put a message into the queue

```
client.addMessage(AccountName.valueOf("test"), QueueName.valueOf("your-queue"), "message").execute();
```

## Get and ack a message from the queue

```
final Response<GetMessageResponse> message = client.getMessage(testAccountName, queueName).execute();

final GetMessageResponse body = message.body();

final String popReceipt = body.getPopReceipt();

final Response<ResponseBody> ackResponse = client.ackMessage(testAccountName, queueName, popReceipt).execute();
```