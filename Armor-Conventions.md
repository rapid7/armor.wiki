This library out of the box provides ways to read/write single Armor column files. But it also provide ways to write and read files in a manner that suites most deployments. When we decided to expand this library to support more sophisticated deployments, our focus been on these 3 points below.

1. Simple easy to use API Armor files.
2. Dynamic schema discovery
3. Multi-tenant

In order to achieve these 3 points, this library has established a conventional pattern for storing the data. Using convention rather than explicit storing locations allows to use to avoid a centralized metastore approach. Rather the goal is to assume the files are setup in a certain way such that we know which tenant, what tables, and what columns exist.

# Armor library convention

## Sharding

All tables in Armor are expected to be sharded or divided up in sections. Sharding is determined by the writer's handling of the entity's id onto which shard it should route to. This is similar to ElasticSearch's sharding for documents where it takes a document's id and mods the hashcode to obtain a shard number. This library provides a similar approach but also it easy for more sophisticated shard strategies. This may be the case if you wanted to have better balanced shards.

## ColumnFiles are independent files

For now column files are independent files with no strict dependencies on other column files. Its up to the Shard to determine whether are group of column files pass its criteria for consistency. As a result each column file holds its own file descriptor and doesn't depend on an external centralized store for any other values. Thus unlike storage formats like Parquet or Druid's segment file, a reader can strictly only download the column of interest.

However, aggregating a shard's column files into 1 file has benefits especially in terms of managing consistency and better efficiency if most of the queries span all the columns in the first place. Which is why may define a standard for grouping these file into one.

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

Because our main focus was integrating with a distributed remote file system like S3, our transaction model is designed within the boundaries of S3. In order to understand the reasoning behind the current approach, I'd like outline 2 features of s3's consistency model which are

* read after new write is guarenteed
* read after existing write is also guaranteed.

as well as Armor's colunmn file convention that each file is independent of each other

With these boundaries in place, we've taken a simple transactional model where we uncommitted writes are placed in a staging like directory (in this case a system's temporary storage). When the writer is set to commit, the commit process proceeds as follows.

1. Upload the staging files to the remote destination using the unique transaction id generated earlier.
2. Once completion is done, update the CURRENT file with the transaction. 
3. At this point in time the new directory will be active as CURRENT has been updated by S3.

Notice we don't overwrite the existing column files even with s3's guarantee because to truly ensure consistency, we must update all the shard's column files atomically not one at a time. (If we applied merged the columnfile into 1 and store that then that could work. Hence we leave open the possibility for merged columnfile).

Rather we create brand new files for a shard which is guaranteed to exist if a read request is made. Once all the files have been saved, we then update the CURRENT file which points to the new set of files for the shard. This is also guaranteed, at which point we the new directory is active and the old deactivated.

NOTE: Every update in Armor only requires a single shard or more to be updated. Thus it does not require a full download of all the shards and save. For this reason some shards with the table may have differing transactional values.

## Armor Layout convention

In order to support multi-tenancy, all files for a tenant a separated by path at the root level. This is followed by the table which is broken up by shard. Within a shard may find 1-X transaction folders. To know which folder is active, simple cat the CURRENT file which should point to the latest. Clicking on the folder you should then see the column files for that shard.

```
/${tenant}/${table}/${shard}/${transaction}/columnFile
```




