Welcome to the armor wiki!

# What is Armor

Armor is a entity based columnar storage format. It is column based similar to Parquet but is focused on building column based tables in a fashion that is easy to write to. We achieve this by taking a entity based approach. So rather than strictly inserting/deleting/updating rows, we update entities. The entities can be a one to one or one to many fashion. Natively the file format tracks entities in an index like structure. This allows for inserts, updates and deletes to be fast.

# Reasons for Armor

  We use a lot of PrestoDB with parquet on s3. However, over the years we found building parquet to be a labor intensive process. The main reason why is that our parquet pipeline requires multi-tenancy in the thousands. It is also required that the data is isolated such that no 2 tenants reside on the same partition. We can do this in part via schema isolation using Hive as our metastore. However, working directly with the Hive metastore isn't as straightforward and finding the right libraries and versions for upgrades can be a big pain. 

  Another pain point is how we build Parquet files which is through Spark. We've developed a sophisticated system where we have multiple Spark clusters that continuously run and integrate but that approach has its limits and isn't easy to maintain. Finally we use spark because we wanted the simplicity of using Spark's Dataframes to build parquet files. However, this leads to inefficient updates since the Spark DataFrame approach is ideal for large batch jobs. 

   We've looked at using the java libraries to directly write Parquet as well, but found that approach to be laborious for our developers. We also did some research and proof of concepts with the Cassandra connector, ElasticSearch connector and Druid connector. However, all the connectors weren't designed to push large amount of results over the wire to PrestoDB. Thus we came to the conclusion that we had to build our format that could fit our use case requirements which were.

1. Optimized for updating entities (our pipeline deals with entities and thus the full up to date state of the entity is passed from subystem to subsystem). For our format, we assume we will be updating entities.
2. No centralized metastore. Schema and tenant discovery is dynamic. There is no pre provision process that is required to write. Simply write when ready.
3. Must be mult-tenant at the data level.
4. Simplified ways to write data. Essentially collect entities, start transaction, transform, write, and commit.
5. Simple ingestion architecture, simply pull data from a queue, and write directly to a table. No centralized cluster management system or staging directory.
6. Performant writes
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


