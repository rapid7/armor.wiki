This library out of the box provides ways to read/write single Armor column files. But it also provide ways to write and read files in a manner that suites most deployments. When we decided to expand this library to support more sophisticated deployments, our focus been on these 3 points below.

1. Simple easy to use API Armor files.
2. Dynamic schema discovery
3. Multi-tenant
4. Time Series support

In order to achieve these 3 points, this library has established a convention for storing the data. Using convention rather than storing location values allows us to use to avoid a centralized metastore. Rather the goal is to assume the files are setup in a certain way such that we can dynamical inspect which tenant, what tables, and what columns exist.

# Armor library convention

## Sharding

All tables are expected to be sharded. Sharding is determined by the how the writer maps an entity's unique id to a shard number. This is similar to ElasticSearch's sharding approach for documents where it takes a document's id and mods the hashcode to obtain a shard number within an index. This library provides a similar approach but also it allows for customized sharding strategies. For example you may track which entities are on which shard in another system and for the sake a balancing shards may map the entity to that an smaller shard. With this approach you bypass the mod/hashcode approach with a complete customized version.

## ColumnFiles are independent files

For now column files are independent files with no strict dependencies on other column files. This means you can technically read a column and write columns independent of other columns. This can lead for higher faster reads and writes. However, with this freedom brings about a higher criteria for consistency checks between columns within a shard. For example, if there is no consistency checking then columns A, B, C may arrange their entity's data each in their own unique order. This library via the ShardWriter ensure both the order and rows per entity align both on write and commit stages. 

## ColumnFile Naming convention

Independent Column files follow a simple naming convention of ${name}_${type} where name is the column name and type is the a code value to represent the column's datatype. The datatypes and mapping are

* Integer - I
* String - S
* Long - L
* Float - F
* Double - D
* DateTime - DT
* Boolean - B

## Transaction convention

**IMPORTANT: Armor's transaction model doesn't handle concurrent write requests from 2 or more processes on the same table. It is required that writes establish their own locking standard either at the table or tenant level before one starts to write to the tables. There are various ways to establish external locks include existing RDBS approaches, Redis locks or DynamoDB locks.**

Because our main focus was integrating with a distributed remote file system like S3, our transaction model is designed within the boundaries of S3. In order to understand the reasoning behind the current approach, I'd like outline 2 features of s3's consistency model which are

* read after new write is guaranteed
* read after existing write is also guaranteed. (recently released)

Also consider colunmnfile convention where each file is independent of each other

With these boundaries in place, we've taken a simple transactional model where uncommitted writes are placed in a staging like directory co-located with the ingestor's process. (in this case a system's temporary storage). When the writer commits, the commit process proceeds as follows.

1. Upload the staging files to the remote destination using the unique transaction id generated earlier.
2. Once upload is done, update the CURRENT file with the transaction. 
3. At this point in time the new directory will be active because CURRENT was the last to be updated.

Notice we don't overwrite the existing column files even with s3's guarantee because to be truly consistent in this manner, we must update all the shard's column files atomically not one at a time. (If we used a aggregate columnfile approach like Druid's smoosh approach then that could work).

NOTE: Every update in Armor only requires a single shard or more to be updated. Thus it does not require a full download of all the shards and save. For this reason some shards within the same table may have differing transactional values.

## Armor TimeSeries/File Layout convention

Out of the box, the library provides both multi-tenant and timeseries support. In order to support both, the convention for directory layout  structure is as follows.... 

```
/${tenant}/${table}/${interval}/${intervalStart}/${shard}/${transaction}/columnFile
```
At the root level, everything is partitioned by tenant. This is followed by a listing of tables within the tenant. To support timeseries, we define the interval which is can be SINGLE, MONTHLY, DAILY etc. This is followed up by the start of the interval and then shard and last transaction.

The default interval is SINGLE, which is basically gives you the latest and greatest. Its startInterval is the 1970-01-01T00:00:00Z, which is the epoch start time. 







