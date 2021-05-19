Welcome to the armor wiki!

# What is Armor

Armor is an **entity** based columnar storage file format. Similar to Parquet and ORC.

# Why Armor? What problem are we trying to solve.

The reasons for Armor stems from our initial use of our Emr/Spark/Parquet/Presto ingestion pipeline. Although it works we had some major pain points that motivated us to want to improve our current process. To give you a better idea of what problems we faced here are some of the issues we faced.

* High Learning curve

We are very reliant on EMR/Hive/Spark/S3/Parquet to build Parquet files. These set of technologies is dependent on the hadoop framework to run on. Thus to get started on this whole process requires a good knowledge not only of Parquet, but Spark and Hadoop. Our desire was to simplify the process such that even a junior developer can start building these files on day 1.

* Complex and Rigid system.

Spark in itself needs to run Hadoop like framework.




Another inflexible aspect we constantly run into is the need for a centralized metastore. In most cases this isn't an issue when your set of tables is static. However our multi-tenant implementation is a schema per tenant. So on top of having to provision schemas for each new tenant, making small changes like adding, dropping columns becomes a time consuming process. On top of that, the hive abstraction over the metastore made a JDBC style SQL statement turn into a hive statement. To sum it up, there is really no reason for the have metastore except to know what the data will look like. 

* Complexity

One of the major drawbacks we had towards using Spark (various streams, job batch like system, spark needs to run in a spark container les




2. Time series


3. Complexity
3. Cost





  We use a lot of PrestoDB with parquet on s3. However, over the years we found building parquet files to be a labor intensive process. The main reason is that our parquet building pipeline supports multiple tenants (in the thousands). Thus no 2 tenants can have their data reside in the same partition. We fulfill this requirement via schema isolation through the Hive metastore. Using the metastore gives us the ability to isolate customer's data on s3 but also require you use their libraries execute schema management commands. This in our minds added unneeded complexity especially when had to upgrade between versions.

  Another pain point in our pipeline is how we build Parquet files via Spark. Currently we've developed a sophisticated auto-scaling system where we have multiple Spark clusters that continuously integrates data streaming in. However, the approach has its limits and isn't easy to manage and extend. The reason we chose Spark is due to the simplicity of using SparkSQL to create parquet files. However, we also found this can lead to inefficient updates for small updates (couple rows or entities).
  We looked into writing our own parquet files without Spark or using alternative storage formats that presto supported such as ElasticSearch, Druid, Cassandra, etc. But all in all we came to the conclusion that we had to build our format that could fit our unique desires which were.....

1. Optimized for updating entities (our pipeline deals with entities and thus the full up to date state of the entity is passed from subsystem to subsystem). For our new format, we assume we will be updating up to date entities per event.
2. We desire a decentralized metastore where schema and tenant discovery is dynamic. There is no pre provision process required to write.
3. Must be multi-tenant at the storage level. We found the data had to completely partition by tenant in some manner truly perform.
4. Coding for writing to a table is simple. Ideally everything can be captured in one screen.
5. Simple architecture. Our parquet building pipeline is complex. Our desire is to build an extremely simple architecture where ingestors will take messages from a queue, convert the message to an object and write to the table directly. Our desire is to avoid multiple staging directories, multiple-complex transformations, and centralized write orchestration approach.
6. Writes for a single or small set of messages per tenant must be fast.
7. Out of the box time-series support.

# How is Armor broken down

There are three main parts to this repo which are armor-base (core support classes), armor-write (for writing armor files), and armor-read (for reading armor files). At its core Armor is just file format **_it does NOT define HOW to write to or read armor files_**.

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
 * For one to many tables, partial updates of an entity isn't allowed.
 * Since columns are individual files, then ensuring consistency among column peers is more complex.


