Welcome to the armor wiki!

# What is Armor

Armor library that defines an **entity** based columnar storage file format, similar to Parquet and ORC. The library provides ways to read and write armor files easily. This armor tables were designed to be read by Presto but can be read via the library as well.

# Why Armor? What problems are we trying to solve.

The reasons for Armor stems from our initial use of our Emr/Spark/Parquet/Presto ingestion pipeline. Although it works we had some major pain points that motivated us to want to improve our current process. To give you a better idea of what problems we faced here are some of the issues we faced.

## **Complex Deployment from top to bottom**

Due to our dependence on Spark we are forced to rely on a Hadoop based cluster such Amazon EMR. Now it is possible to run Spark standalone but it isn't the convention that most Spark applications are run in. Doing the unconventional things in itself brings about further unknown complexities. On top of that most Spark applications are job based meaning run once vs run perpetually. We monitor the amount of work and the state of each clusters and constantly see if we need to submit more jobs, kill jobs, kill clusters, create clusters etc. 

Another complexity is the need for a Hive metastore. The hive metastore is required for Presto to read parquet files. Without it presto doesn't know what the shape of the parquet tables looks like. Thus in order to use Presto and Parquet you'll need Hive. However, requiring a metastore is cumbersome. First the hive metastore database (postgres or mysql backed) is abstracted by the Hive library. This abstraction can present problems since a) Upgrading between versions is risky b) The client-side libraries that are available to interact with the hive metastore aren't easy to use. In fact we've found that simpler using a hadoop cluster to connect to the metastore and executing jobs to perform essentially SQL like operations. Finally for multi-tenant deployments where a schema equates to one tenant, executing standard DDL statements is taxing. Things like adding or dropping a column requires spanning through all schemas. Adding new tenants requires a DDL scripts to be run against.

Finally building the right type of spark clusters is a process. Often you you'll want the right mix of resources allocated between workers and masters to achieve an expected level of performance. This really varies per pipeline and thus adds another of complexity that has to be understood in order to achieve optimal performance. Below is an AWS tuning guide for EMR Spark clusters.

[best-practices-for-successfully-managing-memory-for-apache-spark-applications-on-amazon-emr](https://aws.amazon.com/blogs/big-data/best-practices-for-successfully-managing-memory-for-apache-spark-applications-on-amazon-emr/)

## **High Learning curve**

Our stack in this domain is comprised of Presto/EMR/Hadoop/Hive/Spark/S3/Parquet. Though these technologies are popular and well-known. They are not as ubiquitous in the java world such as Spring. What we have found is that most Java developers have very little experience in these technologies and finding someone to fill these roles isn't as easy. On top of that I've found some of these technologies to does require a lot of background and experience to really be adept in it. Thus I would say the learning curve for becoming good in these sets of technologies is high.

## **Lack of time series features**

One thing that we found to be lacking in our rollout for building parquet files is the slow nature of building time based tables. For us, we snapshot each and every table for each tenant on a weekly basis. The snapshot approach though is slow in nature and if you want to snapshot at smaller intervals such as hour or day then the process of snapshoting over so many tables across all tenants may go over the interval you desire to establish. Another drawback is that each and every new snapshot must be notified to Hive of its existence. Another strong tight coupling with metastore.

Another feature that we'd like to enable is recording events over time, which is basically the opposite of snapshoting. However, trying to build this type of table using Spark across thousands of tenants is complex. Perhaps it is beyond the design of what Spark is meant for. But the lack of the ability to build these type of tables precludes us from providing richer features to our users.

## **Requires diffing**

This often applies to a good number of data ingestion pipelines where often some part of the pipeline has to execute a diff against an entity often identified by a unique key. Often you'll load what is stored into memory and compare what you are getting. Systems will then execute deletes, updates, inserts to accommodate this pattern. 

More efficient approaches push this logic down into the data layer. Essentially attempting to avoid the cost of the diff by executing a delete/insert. For example a simple way to do this in a relational database is this.

```
start_xact()
DELETE FROM table where id = 1
INSERT INTO TABLE (id, col1, col2, col3)
VALUES(1, 100, "fred", "texas")
VALUES(1, 120, "fred", "california")
VALUES(1, -1, "tom", "vermont")
VALUES(1, 300, "tom", "california")
commit()
```
ORM frameworks like Hibernate make this extremely simple for the developer to do. The above example could be done simply like this if your POJO is fully initialized.

```
MyObj pojo = getPojo()
tx = session.beginTransaction();
session.update(pojo)
tx.commit()

```

Performance wise this can be fast or slow but it is much more domain driven which is a plus. Spark doesn't provide this level of abstraction so developers generally must use the former pattern to accomplish this. Performance wise either isn't ideal approach isn't idea because there could be a lot of network shuffling and table row shifting to execute this type of write operation.

## **High Cost, hard to optimize**

Due to the clustered nature of running Hadoop, you often pay a premium since you must run at least 1 master and 1 worker to launch 1 cluster dedicated for ingesting. However, most often you'll need to run at least 2 if not 3 or more workers to be able to concurrently process more events and tables. Not only is there additional cost in running these clusters but there is additional cost in maintaining a metastore as well as maintaining and orchestrating the clusters. 

# How does Armor address the problems?

## **Simple architecture leads to simple deployment**

All you need to build Armor tables is to know Java and use the library. There is no dependence on frameworks, technologies and other libraries. Deploying a pipeline to start and building armor tables is super simple. You can have a single thread or process build and update a portion of an armor table in safe consistent fashion. This gives you the ability to run many java based microservices on host machines, VMs or containers that write to many different or the same table. 

On top of that, there is no metastore required to pre-define what you'll be building. Rather the table definitions are based off what you build. This includes time based tables, columns, schemas that you had to define before you started writing.

Finally Armor tables can reside on simple to use file-systems like S3 and standard file systems. All you have to do is pick the file-system and a root destination. Armor will then start to build armor tables in a multi-tenant fashion.

## **Low learning curve**

Armor is just a library where our goal is provide simple APIs to build tables. There is no need to learn a framework or memorize an abundant set of APIs and settings to get started. Or goal here is have even the most junior java developer start to write Armor tables as easily as possible. If you know experience building java applications then it shouldn't take more than a hour to get started.

## **Supports time series**

While we designed and built armor we also tackled the time-series features that we lacked but desired. The Armor api provides simple ways to dynamically create time based tables at various intervals down to the minute level. Because its all calendar based it can leap years, daylight savings to have accurate intervals for weeks, days, and months. 

## **No diffing, more natural way to update entities**

We tailed our API in a similar simple fashion like Hibernate. It is very domain driven and easy for the user to understand. Underneath the covers, we designed the format to take advantage of the entity/domain driven process we were running in. You can check [here](https://github.com/rapid7/armor/wiki/Armor-Format-Specification) for further details but for a brief explanation here it is. 

> The Armor file format maintains an entity index that tracks what portion of the file belongs to which entity. Since all of an entities and their data is store in a contiguous region of the file. For each new version of the entity we can simply append the new entity contents to the end file and soft delete the previous region. This avoid shuffling and makes it easy and fast to compact the soft deleted regions in one pass.

## **Low Cost easy to quantify**

No metastore, no cluster allow us to tune and optimize for cost more efficiently. Instead of having to run 100 instances we could perhaps do to the same level of ingestion for 10 instances or 20 containers. It is much easier to extract more power in this model than the cluster model than a master/worker cluster model. 

# How is Armor broken down

There are three main parts to this repo which are armor-base (core support classes), armor-write (for writing armor files), and armor-read (for reading armor files).

The library does provide a set of patterns and classes to read and write Armor files. On the read side we primarily deal with 2 ways to read armor files which is locally on disk via a set of APIs or a specialized reader that reads the file as quickly and efficiently as possible in order to run on PrestoDB.

Writing Armor files can be customized to suit whatever the use-case is, but out of the box we provide ways to write Armor files either to local disk or Amazon S3. Either approach supports transactions.

# Armor Weak-points
 * The format doesn't lend itself to perfectly balanced shards.
 * Since Armor is entity based where one entity has one to many rows. There is no way to update just a portion of an entity. Users are responsible that each update contains the full state of the entity. 


