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

## FastArmorReader

The FastArmorReader is designed and optimized for use with PrestoDB. The APIs require more of understanding of how Presto would want the data. If you want to see working see below for an example

```
     FileReadStore fileReadStore = new FileReadStore(directory);
     FastArmorReader fastArmorReader = new FastArmorReader(fileReadStore);
     FastArmorBlockReader blockReader = fastArmorReader.getColumn(tenant, "mytablename", "columnname", shardNum);
     FastArmorBlock block = blockReader.getStringBlock(numRows);
     block.getSlice();  // Get a vrialbe

```
