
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

## Read a asset software CSV file to a String based table.

```
public class SpecialDriverWrite {
  private static final Logger LOGGER = LoggerFactory.getLogger(SpecialDriverWrite.class);
  private static final long K = 1024;
  private static final long M = K * K;
  private static final long G = M * K;
  private static final long T = G * K;

  public static String convertToStringRepresentation(final long value) {
    final long[] dividers = new long[] {T, G, M, K, 1};
    final String[] units = new String[] {"TB", "GB", "MB", "KB", "B"};
    if (value < 1)
      throw new IllegalArgumentException("Invalid file size: " + value);
    String result = null;
    for (int i = 0; i < dividers.length; i++) {
      final long divider = dividers[i];
      if (value >= divider) {
        result = format(value, divider, units[i]);
        break;
      }
    }
    return result;
  }

  private static String format(final long value,
                               final long divider,
                               final String unit) {
    final double result =
        divider > 1 ? (double) value / (double) divider : (double) value;
    return new DecimalFormat("#,##0.#").format(result) + " " + unit;
  }

  private static List<ColumnName> buildColumns() {
    return Arrays.asList(
        new ColumnName("family", DataType.STRING.getCode()),
        new ColumnName("vendor", DataType.STRING.getCode()),
        new ColumnName("product", DataType.STRING.getCode()),
        new ColumnName("version", DataType.STRING.getCode()));
  }

  public static void main(String[] args) throws IOException {
    ModShardStrategy mss = new ModShardStrategy(10);
    String csvInput = args[0];
    String targetLocation = args[1];

    FileWriteStore fileStore = new FileWriteStore(Paths.get(targetLocation), mss);
    ArmorWriter aw = new ArmorWriter("test", fileStore, 10, false, null, null);
    String transaction = aw.startTransaction();
    Instant start = Instant.now();
    try (BufferedReader csvReader = new BufferedReader(new FileReader(csvInput))) {
      String row;

      boolean headersSet = false;
      int count = 0;
      int assetIdColumn = -1;
      int familyColumn = -1;
      int productColumn = -1;
      int vendorColumn = -1;
      int versionColumn = -1;
      Asset currentAsset = new Asset();
      List<Entity> entities = new ArrayList<>();
      while ((row = csvReader.readLine()) != null) {
        count++;
        if (count % 10000000 == 0) {
          System.out.println("Traversed through " + count + " going to write for " + entities.size() + " entities");
          long mark = System.currentTimeMillis();
          aw.write(transaction, "testorg1", "asset_sw", entities);
          System.out.println("End write took " + (System.currentTimeMillis() - mark) / 1000 + " seconds");
          long mark2 = System.currentTimeMillis();
          aw.save(transaction, "testorg1", "asset_sw");
          entities.clear();
          System.out.println("End saving took " + (System.currentTimeMillis() - mark2) / 1000 + " seconds");
        }
        String[] data = row.split(",", -1);
        if (!headersSet) {
          boolean isHeader = Arrays.stream(data).anyMatch(d -> d.equalsIgnoreCase("assetId"));
          if (!isHeader) {
            System.out.println("Need headers " + row);
            throw new RuntimeException("Need headers, here are the rows " + data);
          } else
            System.out.println("Detected headers " + row);

          for (int ii = 0; ii < data.length; ii++) {
            if (data[ii].equalsIgnoreCase("assetId"))
              assetIdColumn = ii;
            else if (data[ii].equalsIgnoreCase("family"))
              familyColumn = ii;
            else if (data[ii].equalsIgnoreCase("product"))
              productColumn = ii;
            else if (data[ii].equalsIgnoreCase("version"))
              versionColumn = ii;
            else if (data[ii].equalsIgnoreCase("vendor"))
              vendorColumn = ii;
          }
          LOGGER.info("The columns selected are {}:{}:{}:{}:{}", assetIdColumn, familyColumn, productColumn, versionColumn, vendorColumn);
          headersSet = true;
          continue;
        }
        try {
          String assetId = data[assetIdColumn];
          if (currentAsset == null || currentAsset.assetId == null || !currentAsset.assetId.equals(assetId)) {
            if (currentAsset != null && currentAsset.assetId != null) {
              Entity entity = Entity.buildEntity("assetId", currentAsset.assetId, System.currentTimeMillis(), null, buildColumns());
              for (Software s : currentAsset.software) {
                entity.addRow(s.family, s.vendor, s.product, s.version);
              }
              entities.add(entity);
            }
            currentAsset = new Asset();
            currentAsset.assetId = assetId;
          }

          Software sw = new Software();
          if (data.length > familyColumn)
            sw.family = data[familyColumn];
          if (data.length > productColumn)
            sw.product = data[productColumn];
          if (data.length > vendorColumn)
            sw.vendor = data[vendorColumn];
          if (data.length > versionColumn)
            sw.version = data[versionColumn];

          currentAsset.software.add(sw);
        } catch (ArrayIndexOutOfBoundsException e) {
          LOGGER.info("Unexpected error for {}", row, e);
          throw e;
        }
      }
      aw.close();
      System.gc();
      System.out.println("going to exit took " + Duration.between(start, Instant.now()));
      System.exit(0);
    }
  }

  public static class Asset {
    private String assetId;
    private final List<Software> software = new ArrayList<>();
  }

  public static class Software {
    private String family;
    private String vendor;
    private String product;
    private String version;
  }
}
```

## Import asset software csv into a table of integers

```

public class SpecialDriverWrite1 {
  private static final Logger LOGGER = LoggerFactory.getLogger(SpecialDriverWrite1.class);
  private static final long K = 1024;
  private static final long M = K * K;
  private static final long G = M * K;
  private static final long T = G * K;

  public static String convertToStringRepresentation(final long value) {
    final long[] dividers = new long[] {T, G, M, K, 1};
    final String[] units = new String[] {"TB", "GB", "MB", "KB", "B"};
    if (value < 1)
      throw new IllegalArgumentException("Invalid file size: " + value);
    String result = null;
    for (int i = 0; i < dividers.length; i++) {
      final long divider = dividers[i];
      if (value >= divider) {
        result = format(value, divider, units[i]);
        break;
      }
    }
    return result;
  }

  private static String format(final long value,
                               final long divider,
                               final String unit) {
    final double result =
        divider > 1 ? (double) value / (double) divider : (double) value;
    return new DecimalFormat("#,##0.#").format(result) + " " + unit;
  }

  private static List<ColumnName> buildColumns() {
    return Arrays.asList(
        new ColumnName("family", DataType.INTEGER.getCode()),
        new ColumnName("vendor", DataType.INTEGER.getCode()),
        new ColumnName("product", DataType.INTEGER.getCode()),
        new ColumnName("version", DataType.INTEGER.getCode()));
  }

  public static void main(String[] args) throws IOException {
    ModShardStrategy mss = new ModShardStrategy(10);
    String input = args[0];
    String targetDir = args[1];
    FileWriteStore fileStore = new FileWriteStore(Paths.get(targetDir), mss);
    ArmorWriter aw = new ArmorWriter("test", fileStore, 10, false, null, null);
    String transction = aw.startTransaction();
    Instant start = Instant.now();
    try (BufferedReader csvReader = new BufferedReader(new FileReader(input))) {
      String row;

      boolean headersSet = false;
      int count = 0;
      int assetIdColumn = -1;
      int familyColumn = -1;
      int productColumn = -1;
      int vendorColumn = -1;
      int versionColumn = -1;
      Asset currentAsset = new Asset();
      List<Entity> entities = new ArrayList<>();
      while ((row = csvReader.readLine()) != null) {
        count++;
        if (count % 10000000 == 0) {
          System.out.println("Traversed through " + count + " going to write for " + entities.size() + " entities");
          long mark = System.currentTimeMillis();
          aw.write(transction, "testorg1", "asset_sw_int", entities);
          System.out.println("End write took " + (System.currentTimeMillis() - mark) / 1000 + " seconds");
          long mark2 = System.currentTimeMillis();
          aw.save(transction, "testorg1", "asset_sw_int");
          entities.clear();
          System.out.println("End saving took " + (System.currentTimeMillis() - mark2) / 1000 + " seconds");
        }
        String[] data = row.split(",", -1);
        if (!headersSet) {
          boolean isHeader = Arrays.stream(data).anyMatch(d -> d.equalsIgnoreCase("assetId"));
          if (!isHeader) {
            System.out.println("Need headers " + row);
            throw new RuntimeException("Need headers, here are the rows " + data);
          } else
            System.out.println("Detected headers " + row);

          for (int ii = 0; ii < data.length; ii++) {
            if (data[ii].equalsIgnoreCase("assetId"))
              assetIdColumn = ii;
            else if (data[ii].equalsIgnoreCase("family"))
              familyColumn = ii;
            else if (data[ii].equalsIgnoreCase("product"))
              productColumn = ii;
            else if (data[ii].equalsIgnoreCase("version"))
              versionColumn = ii;
            else if (data[ii].equalsIgnoreCase("vendor"))
              vendorColumn = ii;
          }
          LOGGER.info("The columns selected are {}:{}:{}:{}:{}", assetIdColumn, familyColumn, productColumn, versionColumn, vendorColumn);
          headersSet = true;
          continue;
        }
        try {
          String assetId = data[assetIdColumn];
          if (currentAsset == null || currentAsset.assetId == null || !currentAsset.assetId.equals(assetId)) {
            if (currentAsset != null && currentAsset.assetId != null) {
              Entity entity = Entity.buildEntity("assetId", currentAsset.assetId, System.currentTimeMillis(), null, buildColumns());
              for (Software s : currentAsset.software) {
                entity.addRow(s.family, s.vendor, s.product, s.version);
              }
              entities.add(entity);
            }
            currentAsset = new Asset();
            currentAsset.assetId = assetId;
          }

          Software sw = new Software();
          if (data.length > familyColumn)
            sw.family = data[familyColumn].hashCode();
          if (data.length > productColumn)
            sw.product = data[productColumn].hashCode();
          if (data.length > vendorColumn)
            sw.vendor = data[vendorColumn].hashCode();
          if (data.length > versionColumn)
            sw.version = data[versionColumn].hashCode();

          currentAsset.software.add(sw);
        } catch (ArrayIndexOutOfBoundsException e) {
          LOGGER.info("Unexpected error for {}", row, e);
          throw e;
        }
      }
      aw.close();
      System.out.println("going to exit took " + Duration.between(start, Instant.now()));
      System.exit(0);
    }
  }

  public static class Asset {
    private String assetId;
    private final List<Software> software = new ArrayList<>();
  }

  public static class Software {
    private int family;
    private int vendor;
    private int product;
    private int version;
  }
}

```