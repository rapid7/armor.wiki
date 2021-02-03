Welcome to the armor wiki!

# What is Armor

Armor is a entity based columnar storage format. Its column based similar to another popular format (Parquet) but is focused on building the column based tables in a fashion that is easy for developers to deploy. We achieve this by taking a entity based approach. So rather than strictly insert/delete/update rows, we update entities. The entities can be a one to one or one to many its up to the user to decide. Naitvely the format tracks entities. This allow for quicker updates and deletes. See further documentation for details.

# How is Armor broken down

There are three main parts this repo which are the format implementation, writing, and reading. At its core Armor is just file format it does NOT define HOW you write or build an armor file. It also does NOT define HOW you read the files. It use up to the implementor to decide how to best read and write Armor files.

However, the library does provide a set of patterns and classes to read and write Armor files. On the read side we primarily deal with 2 ways to read armor files which is locally via a set of APIs or a specialized reader that is optimized for PrestoDB to try and use a zero-copy approach as much as possible. 

Writing Armor files can also be customized to suit whatever use-case, but out of the box we provide ways to write Armor files either to local disk or Amazon S3. There various ways you can write that may be more optimal, but as of today, we are primarily focused on writing to S3 in the most consistent, transcational, and efficient way possible.

# Armor Format Advantages/Disadvantages

The Armor format has its advantages and disadvantages when it comes to other formats, below is a general list between the pros/cons.

## Format Advantages
 * The format lends itself to faster writes compared to its peers due to the index each column stores.
 * Deletes are faster as well, since all delete are soft deleted.
 * Each column is within a shard and table is independent of each, this leads to higher concurrency and allows avoids unnecessary column downloads if the data must be accessed over the network.
 * It is simple the format has little influence from other frameworks, protocols, or libraries. Put simply its just a binary file except we also provide readers, writers and presto connectors
 * Enough information is stored at the entity level such that writers can decide whether to ignore a request, overwrite etc.

## Format Disadvantages
 * Because its entity based, you will never mathematically get perfect evenly shards. So mostly you'll have uneven sharding the question depends on your data pattern and how extreme it may be.
 * Armor is primarily an append only format. Thus as you write more and more you create more and more dead space or fragmentation.  Periodically writers must defrag the column at some configured level. This can be done automatically. NOTE the format doesn't require there be dead space, its up to the write implementation whether they have no dead space at a cost of write slowness.
 * Partial updates at a grain smaller than that entity is not allowed

