# Reading armor files

There are a couple approaches for reading Armor files. This section explores reading it locally meaning files reside on a filesystem you have access to. 

## Using the ReadStore

Probably the easiest approach is using the builtin readstore implementations. Both the s3 and file readstore can be used locally with proper access permission setup. However, both of these readstores assume the data layout in a conventional pattern which is

```
/directoryRoot/tenant/table/shard/columnfiles.*
```

You'll notice columnfiles follow the pattern of "columnName_type" so it could be like "name_S" for name column of string type. This stylistic pattern allows for dynamic schema discovery with need of a centralized database to store table definition. You'll notice metadata files at various levels within the hierarchy. These metadata files are created or updated per save operation.

Once you establish your ReadStore, you can now use 2 of the Readers we ship with the options are

1. FastArmorReader - A highly optimized reader that loads data from file into memory as quickly as possible for prestoDB. Avoid extra copying and is compacted.
2. SlowArmorReader - Leverage the TableSaw Java library to provide users an easy to use API for exploring the table data.

Using readers in general has its advantages vs. directly loading a file. The APIs are simpler and some of the APIs makes it easy to explore the data for every shard vs. focused on a single shard and column file.

### FastArmorReader

The FastArmorReader is designed and optimized for use with PrestoDB. The APIs require more of understanding of how Presto would want the data. If you want to see working see below for an example

```
     FileReadStore fileReadStore = new FileReadStore(directory);
     FastArmorReader fastArmorReader = new FastArmorReader(fileReadStore);
     FastArmorBlockReader blockReader = fastArmorReader.getColumn(tenant, "mytablename", "columnname", shardNum);
     FastArmorBlock block = blockReader.getStringBlock(numRows);
     block.getSlice();  // Get a slice variable
     block.getOffset(); // Get offsets within the slice
     block.getValuesIsNull(); // Which areas are null values
```

You'll notice usage of the Slice library. This is presto specific and slice api isn't as straightforward since you must consider the boolean null array and the offsets. However for a quick way to understand how it should look like you can check it out here

[Example code of slice to understand easily](https://github.com/prestodb/presto/blob/6ff3052e9df1a04613157746e7e779fd54c0c2a1/presto-main/src/test/java/com/facebook/presto/block/TestVariableWidthBlock.java#L121)

The other apis for numeric follow the same pattern but do not have the ideas about slicing.

### SlowArmorReader

The SlowArmorReader is another designed as an alternative to view armor data without using Presto or interacting a highly specialized API. This reader uses the [TableSaw](https://github.com/jtablesaw/tablesaw) library to provide easy to use abstractions over the data. You can use this Reader to write code to explore the data locally. Below is a snippet.

```
     FileReadStore fileReadStore = new FileReadStore(directory);
     SlowArmorReader slowArmorReader = new SlowArmorReader(fileReadStore);
     // Get a column at the scope of a shard
     Column<?> column1 = slowArmorReader.getColumn(tenant, table, columnName, shardNum);
     // Get a column at the scope of a shard with a limit 
     Column<?> column2 = slowArmorReader.getColumn(tenant, table, columnName, limit, shardNum);
     // Get the entire column across all shards
     Column<?> column3 = slowArmorReader.getColumn(tenant, table, columnName);
     // Get find the entity and return the results in tablular format across all shards and columns.
     Table entityResults = getEntity(String tenant, String table, Object entity) {
```

We will be adding more and more API abstractions in the near future.

### Using the ArmorShardColumn classes

The reader classes just mentioned are abstractions that actually use another construct. The advantages of the readers is that is aware of other shards. However, if you are focused on just 1 shard then you can use another class that exposes more APIs and insight into the data. These types of classes are call ArmorShardColumns and like the readers they have two concrete implementations Fast vs. Slow. The semantics of constructing is slightly different but both depend on Readstore

```
// Build create a SlowArmorColumnShard
SlowArmorColumnShard sacs = readStore.getSlowArmorShard(shardId, columnName);
sacs.getEntitiesInt() // Get the corresponding entity id column for the column, essentially the primary key portion if the ids are int types
sacs.getColumn() // Get the column values
...
...
FastArmorColumnShard facs = readStore.getFastArmorShard(shardId, columnName);
facs.getValuesForRecord(entityId) // The value for the entity (only integers can be used, entity dictionary isn't loaded)
facs.getFastArmorColumnReader() // Build a fast column reader at the column level
facs.getMetadata() // Get the column's metadata
...
...
```

## Directly reading the ColumnFile

You can also directly read the file and handle section of the Armor file you wish to use. This just requires a DataInputStream into the file. The semantics might change later on but for now it looks like this

```
   ColumnFileReader cfr = new ColumnFileReader();
    cfr.read(inputStream, (section, is, compressed, uncompressed) -> { // inputream should be DataInputStream
      try {
        if (section == ArmorSection.ENTITY_DICTIONARY) {
          return readEntityDictionary(is, compressed, uncompressed);
        } else if (section == ArmorSection.VALUE_DICTIONARY) {
          return readValueDictionary(is, compressed, uncompressed, cfr.getColumnMetadata());
        } else if (section == ArmorSection.ENTITY_INDEX) {
          return readEntityIndex(is, compressed, uncompressed);
        } else if (section == ArmorSection.ROWGROUP) {
          return readRowGroup(is, compressed, uncompressed, cfr.getColumnMetadata());
        } else
          return 0;
      } catch (IOException ioe) {
        LOGGER.error("Detected an error in reading section {}", section, ioe);
        throw new RuntimeException(ioe);
      }
    });
    metadata = cfr.getColumnMetadata();
```


## Using the ColumnWriter to read

Another way to read armor files is to use the ColumnWriter. This class is the main class that handles updates to new or pre-existing armor files. Unlike Readers though, the writer only loads a portion of the column file in memory which is the entity index, dictionaries and metadata. The RowGroup as well as the entity index are stored locally on a system's disk before pushing out when a save is committed.

You can easily load a ColumnWriter with an pre-existing armor file. The best way to do this is via the WriteStore implementation. Similar to the read the just establish a write store and then call the load


## Using the driver tools

The repository also comes provides a modules that packages a set of drivers your can run as an executable JAR. Each of these drivers can do a couple of things for splitting data, reading data or extracting data from the armor. You may find this to be useful if you are analyzing the contents of the armor file. Below is a listing of the files.


