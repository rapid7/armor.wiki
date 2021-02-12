This library out of the box provides ways to read/write single Armor column files. But it also provide ways to write and read files in a manner that suites most deployments. When we decided to expand this library to support more sophisticated deployments, our focus been on these 3 points below.

1. Simple easy to use API Armor files.
2. Dynamic schema discovery
3. Multi-tenant

In order to achieve these 3 points, this library has established a conventional pattern for storing the data. Using convention rather than explicit storing locations allows to use to avoid a centralized metastore approach. Rather the goal is to assume the files are setup in a certain way such that we know which tenant, what tables, and what columns exist.

# Armor library convention

## Sharding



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


## Transaction convention

Because our main focus was integrating with a distributed remote file system like S3, our transaction convention is designed with the the boundaries of S3. In order to understand the reasoning behind the current approach, I'd like outline 2 features of s3's consistency model which are

* read after new write is guarenteed
* read after existing write is also guaranteed.

## Armor Storage convention

/${tenant}/${table}/${shard}/${transaction}/columnFile





