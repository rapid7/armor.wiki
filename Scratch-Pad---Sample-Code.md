
# Scratch pad code

Below are some scratch pad code that interacts with the various column files locally. **NOTE: This is just scratch pad code, can be used to quickly load and step through the code locally on an IDE.**


## Read a column shard locally

```
  public static void main(String[] args) throws IOException {
    String path = args[0];
    FileReadStore fileStore = new FileReadStore(Paths.get(path));
    List<ShardId> shardIds = fileStore.findShardIds("testorg1", "asset_sw");
    System.out.println(shardIds);

    SlowArmorReader armorReader1 = new SlowArmorReader(fileStore);
    Column<?> test = armorReader1.getColumn("testorg1", "asset_sw", "assetId", 9);
    System.out.println(test.countUnique());
    Set<Object> tt2 = Arrays.stream(test.asObjectArray()).collect(Collectors.toSet());
    System.out.println(tt2.size());

    Instant mark = Instant.now();
    FastArmorReader armorReader = new FastArmorReader(fileStore);
    FastArmorColumnReader fastReader = armorReader.getColumn("testorg2", "asset_sw", "version", 0);
    FastArmorBlock fb = fastReader.getStringBlock(100);

    System.out.println("Took " + Duration.between(mark, Instant.now()) + " to load fast armor shard");
  }
```

## Read some files on disk and print out the summaries

```
public static void main(String[] args) throws IOException {
    Path p1 = Paths.get(args[0]);
    Path p2 = Paths.get(args[1]);
    ColumnWriter writer = new ColumnWriter(new DataInputStream(Files.newInputStream(p1, StandardOpenOption.READ)),
        new ColumnShardId(new ShardId(1, "myorg", "table"), new ColumnName("dd", "I")));
    Map<Integer, EntityRecord> baseLineRecords = writer.getEntites();
    List<EntityRecordSummary> baselineSummaries = writer.getEntityRecordSummaries();

    ColumnWriter writer1 = new ColumnWriter(new DataInputStream(Files.newInputStream(p2, StandardOpenOption.READ)),
        new ColumnShardId(new ShardId(1, "myorg", "table"), new ColumnName("dd", "S")));
    List<EntityRecordSummary> testSummaries = writer1.getEntityRecordSummaries();
    for (int i = 0; i < baselineSummaries.size(); i++) {
      System.out.println(baselineSummaries.get(i).getId() + " vs " + testSummaries.get(i).getId());
      System.out.println(baselineSummaries.get(i).getNumRows() + " vs " + testSummaries.get(i).getNumRows());

      if (!baselineSummaries.get(i).getId().equals(testSummaries.get(i).getId())) {
        System.out.println("Difference here in order maybe expected at " + i + baselineSummaries.get(i) + " " + testSummaries.get(i));
      }
    }
    List<EntityRecord> records = EntityRecord.sortRecordsByOffset(baseLineRecords.values());
    for (EntityRecord er : records) {
      System.out.println("Sorted baseline " + er.getEntityId() + "_" + er.getRowGroupOffset() + "_" + er.getValueLength() + "_" + er.totalLength());
    }
  }
```


```
```