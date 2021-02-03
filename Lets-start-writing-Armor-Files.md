# Overview

For java developers, you should find writing Armor files to be a very easy process with the given builtin libraries. This page goes step by step to outline the minimum steps to get going.

1. Determine how many shards you want your table to be

The first step to do is determine how shards you want your table to have. Shards are like partitions but its fixed (Cant be expanded or decreased with a rewrite more on this later). Since we built armor to run with presto, its recommended to define the number of shards equal to the number or presto worker nodes a cluster may have. Thus for example say you have 16, then we will define all tables to use 16 shards.

2. Determine the shard strategy

We allow shard determination to be customized, but the default or provided shard strategy is use mod approach against the entity id. If the ID of the entity is a string the default shard strategy objects will hash mod and then use the remainder for as the chosen shard.

3. Pick a store

The files have to reside somewhere and out of the box we support two stores which are filesystem and s3. For this example we will pick filesystem. Both filesystem and s3 require a location and both keep are multi-tenant capable. 


4. Convert your business object into Armor Entity objects

Now convert all your business object to Entity objects. You can think of this is converting you java pojos into rows where each Entity object has the columns it wants to right to and the values. Entity objects require an ID which can be String, Long, or Integer. It should be unique, remember if other write requests use the same entity id, then the last write request overwrite the previous ones with the same id unless versioning is enabled. If versioning is enabled 

5. Create an armor instance and start your transaction

No you need to create a writer passing in the store you created earlier. After you created it, start the table update process by create a transaction. What is returned is a transaction id which you will need to update and finally commit.

6. Invoke the write command



