This library out of the box provides ways to read/write single Armor column files. But it also provide ways to write and read files in a manner that suites some deployments. When we decided to expand this library to support more sophisticated deployments, our focus has been on these 4 points below.

1. Simple and easy to use API for Armor files
2. Dynamic schema discovery
3. Multi-tenant at store
4. Time Series support

In order to achieve these 3 points, this library has established a convention for storing the data. Using convention rather than explicit store definitions allows us to avoid a centralized metastore. The goal is to assume the files are setup in a way that we can dynamically inspect which tenant, what tables, and what columns exist.

# Armor library convention

## Sharding

All tables are expected to be sharded. Sharding is determined by the how the writer maps an entity's unique id to a shard number. This is similar to ElasticSearch's sharding approach for documents where it takes a document's id and mods the hashcode to obtain a shard number within an index. This library provides a similar approach but also allows for customized sharding strategies. For example you may track which entities are on which shard and for the sake of balancing shards may want new entities to go a smaller shard. This approach bypasses the mod/hashcode approach.

## ColumnFiles are independent files

For now column files are independent files with no strict dependencies on other column files. This means you can technically read a column and write columns independent of each other. This leads to faster reads and writes in most situations. However, this also requires a higher degree of checking for inconsistencies between columns. For example, if there is no consistency checking then potentially columns A, B, C may arrange their entity's data in their own unique order. The library's ShardWriter ensures both the order and rows per entity align across columns within a shard.

## ColumnFile Naming convention

Independent Column files must follow a simple naming convention of ${name}_${type} where name is the column name and type is the datatype code. The datatype mappings are

* Integer - I
* String - S
* Long - L
* Float - F
* Double - D
* DateTime - DT
* Boolean - B

## Transaction support

**IMPORTANT: Armor's transaction model doesn't handle concurrent write requests from 2 or more processes on the same table. It is required that writers establish their own locking either at the table or tenant level before one starts to write to the tables. There are various ways to establish external locks include existing using RDBS tables, Redis locks or DynamoDB locks.**

Because our main focus is integrating with a distributed file system like S3, our transaction model is designed within the boundaries of S3. In order to understand the reasoning behind the current approach, I'd like outline 2 features of s3's consistency model which are

* read after new write is guaranteed
* read after existing write is also guaranteed. (recently released feature in 2021)

With these boundaries in place, we've taken a simple transactional model where uncommitted writes are placed in a staging like directory co-located with the ingestor's process. (in this case a writer's temporary storage). When the writer commits, the commit process proceeds as follows.

1. Upload the staging files to the remote destination using the unique transaction id generated earlier.
2. Once upload is done, update the CURRENT file with the transaction. 
3. At this point in time the new directory will be active because CURRENT was the last to be updated.

Notice we don't overwrite the existing column files even with s3's guarantee because to be truly consistent in this manner, we must update all the shard's column files atomically not one at a time. (If we used a aggregate columnfile approach like Druid's smoosh files then that could work).

NOTE: Every update in Armor only requires a single shard or more to be updated. Thus it does not require a full download of all the shards to be updated. For this reason some shards within the same table may have differing current values.

## Armor TimeSeries/File Layout convention

Out of the box, the armor stores provides both multi-tenant and timeseries support. In order to support both, the convention for layout  structure is as follows.... 

```
/${tenant}/${table}/${interval}/${intervalStart}/${shard}/${transaction}/columnFile
```
At the root level, everything is partitioned by tenant. This is followed by a listing of tables within the tenant. To support timeseries, we define the interval which is can be SINGLE, MONTHLY, DAILY etc. This is followed up by the start interval time, shard number, and transaction folder.







