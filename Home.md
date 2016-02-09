## Why make a queue on cassandra?

Cassandra is a great datastore that is massively horizontally scaleable. It also exists at a lot of organizations
already.  Being able to use a horizontally scaleable data store means you can ingest incredible amounts of messages.
 
Also by providing a simple docker container that houses an REST web api, you can scale out the queue by tossing 
more docker instances at your cassandra queue.

CassieQ is fully encapsulated and only needs to know your cassandra information. Future work will include 
passing the cassandra cluster credentials and connection information via docker env vars and auto populating
the tracking tables for queues.

## How does CassieQ work?

CassieQ avoids modeling off of deletes by instead bucketizing messages and keeping track of which bucket the reader is on.  The highest level overview is that there is a monotonic value assigned to each message (created by using atomic actions in cassandra). Given the bucket size (which is determined on queue create) messages go into a bucket by doing

```
bucket # = message number % bucket size
```

Messages are always put into the bucket they correlate to, regardless if previous buckets are full.

Readers keep an active pointer to the bucket they are on, only moving off the bucket IFF

- All the messages they have read in the bucket are consumed 
- The monotonic provider has moved past the current bucket


When a message is consumed, it is put into an "invisibility" state.  This means that if the message isn't acked within the visibility timeout it becomes visible again.  Most other queue systems deal with this by detecting severed connections but since cassieq is http based and connectionless we can't rely on that.

When the reader moves off the bucket, it safely tombstones that bucket indicating that the reader has moved off of it.
 This means no more messages will ever show up in the current bucket... sort of

### Repairing delayed writes

There is a condition that you can have a delayed write. For example, assume you generate monotonic ids in this sequence:

```
Id 19
Id 20
Write 20
Write 19
```

In this scenario id 20 advances the monotonic bucket to bucket 1 (given buckets are size 20).  That means the reader tombstones bucket 0. But what happens to message 19? We don't want to lose it, but as far as the reader is concerned its moved onto bucket 1 and off of bucket 0.

This is where the concept of a repair worker comes into play. The repair worker's job is to slowly follow the reader and wait for tombstoned buckets. It has its own pointer (the repair bucket pointer)

If a bucket is tombstoned the repair worker will wait for a configured timeout for _out of order missing messages_ to appear. This means if a slightly delayed write occurs then the repair worker will actually pick it up and then _republish it_ to the last active bucket.

This means we don't necessarily guarantee FIFO, however we do guarantee messages will appear.

### Invisibility

Now the question comes up as how to deal with invisibility of messages. For this there is a separate pointer tracking 
the last invisible pointer.  When a read comes in, we first check the invisibility pointer to see if that message is now visible.

If it is, we can return it. If not, get the next available message.  

If the current invisible pointer is already acked then we need to find the next invisible pointer. This next invisible pointer is the first non-acked non-visible message. If there isn't one in the current bucket, the invisibility pointer moves to the next bucket until it finds one  or no messages exist.

This also means that a message that is marked as invisible for a long period of time can hold up invisible messages behind it. It is not recommended to have inconsistent invisibility times for this reason.

## Clustering

CassieQ supports clustering for the sole reason of synchronizing the repair workers.  Without some sort of coordination, the repair workers could potentially republish a repaired message.  However, if repair workers are confined to work on disjoint queues (i.e. multiple repair workers aren't working on the same queue) then we can vastly diminish this republish rate probability.

If however, clustering isn't something you want enabled, it is possible to disable and all repair workers will work on all queues.