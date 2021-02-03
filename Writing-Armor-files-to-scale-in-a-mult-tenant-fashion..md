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

One of the main requirements for Armor was to support many different tenants and physically isolate their data. Being able to physically separate one tenants data from has an advantage of smaller table sizes in general leads to faster reads. However, as if often the case supporting this type of multi-tenant approach with a streaming can be challenging. If you desire a pure streaming approach with 

## Table

## Shard

## ColumnFile



