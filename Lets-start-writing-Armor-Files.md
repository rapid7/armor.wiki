# Overview

For java developers, you should find writing Armor files to be a very easy process, similar to Hibernate in style. This page goes step by step to outline the minimum steps to get going. However, below is a short blurb code snippet.

```
ShardStrategy shardStrategy = new ModShardStrategy(16)
FileWriteStore fws = new FileWriteStore(Paths.get("/demo"), shardStrategy) {
ArmorWriter aw = ArmorWriter("mywritername", fws, Compression.ZSTD, 16) {
aw.begin(); // Start the transaction
List<ColumnName> columns = Arrays.asList(
    new ColumnName("name", DataType.STRING.getCode()),
    new ColumnName("size", DataType.INTEGER.getCode())
    new ColumnName("version", DataType.STRING.getCode());
List<Entity> entitiesToWrite = new ArrayList<>();

for (MyBusinessObject mbo : mybusinessObjects) {
   String entityId = mbo.getUuid();
   Entity entity = Entity.buildEntity("uuid", entityId, System.currentTime(), "", columns);
   for (NameSizeVersion nsv : mbo.getNameSizeVersions()) {
       entity.addRow(mbo.getName(), mbo.getSize(), mbo.getVersion());
   }
   entitiesToWrite.add(entity);
}
aw.write(tenant, "target_tablename", Interval.SINGLE, Instant.now(), entitiesToWrite);
aw.commit(tenant, "target_tablename");
aw.close();
```

## 0. Determine locking mechanism and include armor-write library.

Armor doesn't provide table or row level locks. Thus if two or more processes update the same table, then you'll run into race condition issues like lost updates. It is important that that the writer before writing to a table or tenant's data obtain a external lock. However, if processes manage to write to the same area, then the LAST not first transaction will be used. The other transaction will fail. The grain for the lock should be at the shard level. You can also lock at the table or tenant level but this will affect you write performance. There are many external locking approaches you can do including using existing RDBS, redis, or dynamo to establish external software locks.

Also import the latest version of armor-write into your pom.

## 1. Determine how many shards you want your table to be

The first step to do is determine how shards you want all your tables to have. Shards are like partitions but its fixed (Cant be expanded or decreased). Since we built armor to run with presto, its recommended to define the number of shards equal to or more than the number or presto worker nodes a cluster may have. Thus for example say you have 16 workers, then the tables to use 16 shards.

## 2. Determine the shard strategy

We allow the shard strategy to be customized, but the default is to use the mod/hashcode approach against the entity id. If the ID of the entity is a string then we hash the string and mod against the targeted number of shards. The remainder is then used as the shard number.

```
ShardStrategy shardStrategy = new ModShardStrategy(16)

```

## 3. Pick a store

The files have to reside somewhere and out of the box we support two stores which are filesystem and s3. For this example we will pick filesystem. Both filesystem and s3 require a root location.

```
FileWriteStore fws = new FileWriteStore(Path path, shardStrategy) {
```

## 4. Create an armor instance and start your transaction

Now you need to create a writer that uses the store you created earlier. You'll notice some parameter options, for now pass 16 for thread count and Compression.ZSTD. After you created it, start the table update process by creating a transaction. What is returned is a transaction id which you can use for reference.


```
ArmorWriter aw = ArmorWriter("myWriter", fws, Compression.ZSTD, 16) {
String xact = aw.begin();
```

## 5. Convert your domain objects into Armor Entity objects

Now convert all your domain objects to Entity objects. Entity objects require an ID which can be String, Long, or Integer. It should also be unique. Remember if other write requests use the same entity id, then the last write request will overwrite the previous one if the last one has a higher version number. Version values must be numeric and always follow highest value wins strategy. If you don't want versioning then simply use the same version value, in which case its last one wins. Below is a possible for-loop converting pojs and storing the entity objects.

```
List<ColumnName> columns = Arrays.asList(
    new ColumnName("name", DataType.STRING.getCode()),
    new ColumnName("size", DataType.INTEGER.getCode())
    new ColumnName("version", DataType.STRING.getCode());
List<Entity> entitiesToWrite = new ArrayList<>();

for (MyBusinessObject mbo : mybusinessObjects) {
   String entityId = mbo.getUuid();
   Entity entity = Entity.buildEntity("uuid", entityId, System.currentTime(), "", columns);
   for (NameSizeVersion nsv : mbo.getNameSizeVersions()) {
       entity.addRow(mbo.getName(), mbo.getSize(), mbo.getVersion());
   }
   entitiesToWrite.add(entity);
}
```

## 6. Invoke the write command

With an ArmorWriter ready and a transaction created, you can now just pass the Entity objects to write. Each write request requires additional params like tenant. This helps the underlying store save the data in a multi-tenant fashion. You also must pick the table that you want to write to. Also note in this example we pass Interval.SINGLE (no timeseries) and a default timestamp. If you used an interval other than SINGLE then the timestamp will is used to determine which interval the write request should go to.

```
aw.write(tenant, "target_tablename", Interval.SINGLE, Instant.now(), entitiesToWrite);
```

### 6a. Want to write more repeat steps 5 and 6

Sometimes you may have a lot to write to but can't write it in one big chunk. In that case, you can break it up into smaller batches before you commit your changes for the changes to take affect.

## 7. All Done now just save.

```
aw.commit();
```

### 7a. Repeat steps 4-7 if so desired

At this point the changes are committed and is stored on the underlying store. However, it doesn't mean you have close and release your resources the ArmorWriter requires. In fact you can keep going until you are truly done. Note: be sure to create a new transaction though, otherwise the system will reject it if it still exists. Once you are truly done and want to free underlying resources simple close the ArmorWriter.

```
// I'm really done, free up the resources used during this write session.
aw.close(); // Can also use try-resources pattern as well.
```

# Recap

Notice there is no need to pre-define schemas and coordinate with some meta-store. The Armor libraries via convention can discover what tenants are out there, the columns for the table etc. Everything should be dynamic in terms of schema creation, discovery and inspection.

Please also check out [Write Deployment considerations](https://github.com/rapid7/armor/tree/master/armor-write)





