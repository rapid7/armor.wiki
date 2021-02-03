Welcome to the armor wiki!

# What is Armor

Armor is a entity based columnar storage format. Its column based similar to another popular format (Parquet) but is focused on building the column based tables in a fashion that is easy for developers to deploy. We achieve this by taking a entity based approach. So rather than strictly insert/delete/update rows, we update entities. The entities can be a one to one or one to many its up to the user to decide. Naitvely the format tracks entities. This allow for quicker updates and deletes. See further documentation for details.

# Armor Advantages/Disadvantages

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

