Welcome to the armor wiki!

# What is Armor

Armor is an **entity** based columnar storage file format. Similar to Parquet and ORC.

# Why Armor? What problems are we trying to solve.

The reasons for Armor stems from our initial use of our Emr/Spark/Parquet/Presto ingestion pipeline. Although it works we had some major pain points that motivated us to want to improve our current process. To give you a better idea of what problems we faced here are some of the issues we faced.

## **Complex Deployment from top to bottom**

Due to our dependence on Spark we are forced to rely on a Hadoop based cluster such Amazon EMR. Now it is possible to run Spark standalone but it isn't the convention that most Spark applications are run in. Doing the unconventional things in itself brings about further unknown complexities. On top of that most Spark applications are job based meaning run once vs run perpetually. We monitor the amount of work and the state of each clusters and constantly see if we need to submit more jobs, kill jobs, kill clusters, create clusters etc. 

Another complexity is the need for a Hive metastore. The hive metastore is required for Presto to read parquet files. Without it presto doesn't know what the shape of the parquet tables looks like. Thus in order to use Presto and Parquet you'll need Hive. However, requiring a metastore is cumbersome. First the hive metastore database (postgres or mysql backed) is abstracted by the Hive library. This abstraction can present problems since a) Upgrading between versions is risky b) The client-side libraries that are available to interact with the hive metastore aren't easy to use. In fact we've found that simpler using a hadoop cluster to connect to the metastore and executing jobs to perform essentially SQL like operations. Finally for multi-tenant deployments where a schema equates to one tenant, executing standard DDL statements is taxing. Things like adding or dropping a column requires spanning through all schemas. Adding new tenants requires a DDL scripts to be run against.

Finally 

## **High Learning curve**

Our stack in this domain is comprised of Presto/EMR/Hadoop/Hive/Spark/S3/Parquet. Though these technologies are popular and well-known. They are not as ubiquitous in the java world such as Spring. What we have found is that most Java developers have very little experience in these technologies and finding someone to fill these roles isn't as easy. On top of that I've found some of these technologies to does require a lot of background and experience to really be adept in it. Thus I would say the learning curve for becoming good in these sets of technologies is high.

## **Time series support**

One thing that we found to be lacking in our rollout for building parquet files is the slow nature of building time based tables. For us, we snapshot each and every table for each tenant on a weekly basis. The snapshot approach though is slow in nature and if you want to snapshot at smaller intervals such as hour or day then the process of snapshoting over so many tables across all tenants may go over the interval you desire to establish. Another drawback is that each and every new snapshot must be notified to Hive of its existence. Another strong tight coupling with metastore.

Another feature that we'd like to enable is recording events over time, which is basically the opposite of snapshoting. However, trying to build this type of table using Spark across thousands of tenants is complex. Perhaps it is beyond the design of what Spark is meant for. But the lack of the ability to build these type of tables precludes us from providing richer features to our users.

## **Cost**

Due to the clustered nature of running Hadoop, you often pay a premium since you must run at least 1 master and 1 worker to launch 1 cluster dedicated for ingesting. However, most often you'll need to run at least 2 if not 3 or more workers to be able to concurrently process more events and tables. Not only is there additional cost in running these clusters but there is additional cost in maintaining a metastore as well as maintaining and orchestrating the clusters. 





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


