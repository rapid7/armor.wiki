Welcome to the armor wiki!

# What is Armor

Armor is a entity based columnar storage format. It is column based similar to Parquet but is focused on building column based tables in a fashion that is easy to write to. We achieve this by taking a entity based approach. So rather than strictly inserting/deleting/updating rows, we update entities. The entities can be a one to one or one to many fashion. Natively the file format tracks entities in an index like structure. This allows for inserts, updates and deletes to be fast.

# Reasons for Armor

  We use a lot of PrestoDB with parquet on s3. However, over the years we found building parquet files to be a labor intensive process. The main reason is that our parquet building pipeline supports multiple tenants (in the thousands). Thus no 2 tenants can have their data reside in the same partition. We fulfill this requirement via schema isolation using Hive as our metastore. There were provision an tenant's tables and have it point to an tenant specific s3 path. However, working directly with the Hive metastore isn't as straightforward and requires you to use their libraries to do what other would be simple JDBC style schema management tasks. We also found upgrading the metastore version to also be an arduous task.

  Another pain point is how we build Parquet files, which is through Spark. Currently we've developed a sophisticated auto-scaling system where we have multiple Spark clusters that continuously integrates data streaming in. However, the approach has its limits and isn't easy to maintain. The main reason we chose Spark is due to the simplicity of using SparkSQL create parquet files. However, we also found this leads to inefficient updates since the SparkSQL/DataFrame is really meant for large batch jobs.
  So after checking out how to directly write our own parquet files and researching alternative storage mechanisms that presto supported such as ElasticSearch, Druid, Cassandra, etc. We came to the conclusion that we had to build our format that could fit our requirements and unique aspects of our pipeline which were.....

1. Optimized for updating entities (our pipeline deals with entities and thus the full up to date state of the entity is passed from subsystem to subsystem). For our new format, we assume we will be updating up to date entities per event.
2. We desire no centralized metastore. Schema and tenant discovery is dynamic. There is no pre provision process that is required to write. Simply write when ready.
3. Must be multi-tenant at the data level. We found the data had to completely partition by tenant in some manner in order to perform.
4. Enable simplified ways to write data. Essentially being able to write Armor files in as little lines of code as possible for developers.
5. Simple ingestion architecture. Our parquet building pipeline is somewhat complex. We desired a simple architecture where input is the queue and output is the storage system. Ingestors will take messages from the queue and write to the store directly. We didn't want staging directories, multiple write transformations, or any kind of centralized system orchestrating the writes. Essentially it has to be decentralized.
6. Performant writes for a single message update.
7. Timeseries support, similar to Druid.

# How is Armor broken down

There are three main parts to this repo which are armor-base (core support classes), armor-write (for writing armor files), and armor-read (for reading armor files). At its core Armor is just file format **_it does NOT define HOW to write to or read armor files_**. It use up to the implementation to decide what is the best way to read and write the files.

However, the library does provide a set of patterns and classes to read and write Armor files. On the read side we primarily deal with 2 ways to read armor files which is locally on disk via a set of APIs or a specialized reader that reads the file as quickly and efficiently as possible in order to run on PrestoDB.

Writing Armor files can be customized to suit whatever the use-case is, but out of the box we provide ways to write Armor files either to local disk or Amazon S3. Both assume a distributed file system to the transactional pattern is setup to support transactions on distributed file systems. There is probably a ton of other ways and destinations you can write armor files to, but as of today, we primarily are focused on writing to S3 in the most consistent, transactional, and efficient way possible.

# Armor Format Advantages/Disadvantages

The Armor format has its advantages and disadvantages when it comes to other formats, below is a general list between the pros/cons.

## Pros
 * Very simple format with little influence from outside frameworks. It was designed to be used by mico-service like ingestors.
 * The format lends itself to faster writes when compared to its peers due to the built-in index each column stores.
 * Allows for soft deletes
 * Columns are individual pieces and are completely independent from other columns within the same table.
 * Format lends itself to fit various data patterns.

## Cons
 * The format doesn't lend itself to perfectly balanced shards.
 * One to many style tables doesn't allow for partial updates of an entity.
 * Since columns are individual files, then ensuring consistency among column peers is more complex.


