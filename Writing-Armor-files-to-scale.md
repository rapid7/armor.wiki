# Writing Armor files to scale in a multi-tenant fashion.

The Armor file format defines how data should be saved in a columnar style format. It doesn't outline how writing and building an Armor file should be done. When this project was started we wanted had four goals in mind 

* 1) Make building armor files as simple as possible.
* 2) Build it in such a way that it can scale
* 3) It must be multi-tenant
* 4) Be faster than our current Spark implementation

# Terms

Before discussion how Armor scales, be familiar with the terms below.

* Shard - A table is divided into a shard.
* Table - A table is composed of one or more shards.
* Tenant - A tenant has one or more tables
* ColumnFile - A columnfile represents a column. A shard has one or more columnfiles.

If you want order the terms by grain it would be (All of this is one to many)

```
Tenant > Table > Shard > ColumnFile
```

## Tenant

One of the main requirements for Armor was to support many different tenants and physically isolate their data. Being able to physically separate one tenants data from another has an advantage of smaller table sizes which leads to faster reads and writes. However, as if often the case supporting this type of multi-tenant approach with a streaming can be challenging when you have to constantly load and unload tables from your writer's disk or memory. If a pure stream appraoch is desired, what we've found is a micro-strategy may satisfy those needs. That with a combination of lots of shards can make it easier to execute stream like writes without a lot of content or heavy data transfer.

## Table

A tenant can have one more tables. The table is the tablular format we wish to present to relational database systems like presto. It will be composed of simply rows and columns.

## Shard

A table is broken down into shards. Each table has a fixed set of shards during its lifttime. If a table's shard number needs to increase or decrease then a migration needs to occur to allow the table be aware of the extra or less amount of shards. Shards are the smallest unit of work a writer can work with. 

## ColumnFile


![Write diagram](https://github.com/rapid7/armor/blob/master/Armor%20Write%20Diagram.png)
