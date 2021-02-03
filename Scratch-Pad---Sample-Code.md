Quickly read some column file locally on disk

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