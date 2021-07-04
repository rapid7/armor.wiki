# Terminology

Before diving into the specification, I'd first like to highlight specific referenced terms in the sec. Please refer to this list and its definition.

* ColumnFile - A single file that represents a column in a table. The file itself is composed of of at least 3 but at most 5 parts which are metdata, version, entity dictionary, value dictionary, entity index, and row group.
* Metadata - Stores metadata about the column including statistics, when it was compressed if its compressed etc.
* Entity - An atomic unit to write, update, and delete data in armor.
* Dictionary - Encodes string values and assign surrogate integers within each file.
* EntityIndex - An index that tracks the state of an entity within the rowgroup. Also contains extra information about its version, instanceId, and whether it still exists.
* RowGroup - The section of armor that stores values for the columns. Think of it as all your row data for that column resides here.
* Roaring Bitmap - A technology used help keep track of null values using a type of compressed bitmap.

# ColumnFile

A column file is composed of 4 to 5 parts. 

The first two parts of a columnfile describe that its an ArmorFile and it what version it is.

* Header
* Version

The next part is the metadata which gives details about the ColumnFile

* Metadata

The next 2 parts of a column file are reserved for dictionaries. One is the entities dictionary which is for entities that use strings to define their entity id. The reason we require their ids to be encoded is to allow the entityIndex section be of fixed pages rather than variable width pages. The other dictionary is for values which aims to reduce the storage overhead for string types for columns that have a lot of repetitive values within the column. Dictionaries provided this repository are JSON based dictionaries, in the future this may change.

* Entity Dictionary
* Value Dictionary

The last 2 parts of the columnfile are reserved for the data which is the EntityIndex and RowGroup. It contains the actual data about the column.

* EntityIndex
* RowGroup

![ColumnFile format](https://github.com/rapid7/armor/blob/master/ColumnFile1.png)

## Compressed/Uncompressed Lengths

Each section within the armor file is preceded by lengths describing compressed and uncompressed length. Both lengths are allocated to use 4 bytes each. If a section is not compressed then that value should be zero. If a section is compressed then uncompressed should reflect the length of the data before it was compressed.

# Header

Every column file must start with a 2 byte Magic header value. The header value for Armor is 

```
0xA1EE
```

# Format Version

A 4 byte version number. Readers/Writers should parse the version to determine whether they can supported the given version.

# Metadata

This section of Armor is reserved for storing all the metadata about the columnfile. The format is up to the implementation, but we may in the near future strictly enforce it be JSON based. Ideal values for the metadata are values like cardinality, column data type, last updated, number of rows etc. The data in the metadata not only helps describe details about the columnfile but can be used by readers or writers to either read the data or write the data in the most efficient way possible.

# Dictionary (Entity and Value)

Armor doesn't allow for variable length values to be stored non-encoded. This is in order to optimize storage space for values that often repeat. It also allows sections of armor to be stored in predictable pages or chunks. Currently dictionaries are read and written in JSON format, but these could be expanded to support more efficient dictionaries formats. NOTE: Some Armor use cases for dictionary require bidirectional support.  

# EntityIndex

The entity index is a section of armor that keeps track of the entities within the columnfile's rowgroup. It is fixed paged length records with 8 distinct parts. The parts are

1. Entity ID

The identifier of the entity. This value is always an integer type. Thus if the entity id is natural a numeric then this value should be unique across other entities in the table. If the natural id of string, then the value store should be the surrogate integer value. The encoding between the string id and surrogate should be mapped within the entity dictionary portion. Because it is a surrogate, uniqueness is of this surrogate is only guaranteed within columfile.

2. RowGroup offset

This 4 byte value indicates where within the rowgroup the start of an entity's values in the column. It essentially is like a pointer in the rowgroup.

3. Value Length

The value length describes how many bytes are assigned to the entity within the row group. Thus if the offset is 10 and the value length is 10 then within the rowgroup the entities values will span 10 bytes from byte offset 10 to 20.

4. Version (Optional)

This defines an entity's version number. This section is optional but must be filled zero value if not used. Using the value can be helpful for ensuring only the latest version of the entity is stored.

5. Delete

This 1 byte value simply determines whether the entity has been marked for deletion. This indicates the entity has been soft deleted.

6. Null Byte Length

If nulls are allowed on the column then this describes how many bytes is reserved for null values. For example say an entity has 2 null values which requires 2 bytes. Thus if an entity started at offset zero with 10 bytes allocated for values. Then the total amount bytes allocated for this entity within the rowgroup is 12 bytes. 

7. Decoded Byte Length

This section should be used for values that have been encoded like string. Decoded Byte length is the true length of entity after encoding. For example if you have 2 strings of length 10 and 15 each, then the value length will be 8 (4 bytes for each value). The decoded length in this example will be 25 bytes. This section is important in order allow readers an exact figure of how much memory to allocate when loading a column file into memory.

8. Instance id

The instance id is extra information you may want to use to correlate an entity's state in column file to some event. It can also be ignored entirely in which case it will just be zeroed out. The main purpose of this value is to track write events back to the originating event. We reserved 36 bytes for this section in order to support UUID-4 values. You may use values of lesser length in which case it will be appended with zero.

![Entity Record Index](https://github.com/rapid7/armor/blob/master/EntityRecordIndex.png)

## RowGroup 

RowGroup section of Armor contains all the actual values for the column as well as possible null values. Basically its a set of values grouped by entity. Each section with the rowgroup belongs to one entity as defined by the EnityRecord's offset, value and null length. It is one contiguous section for an entity and isn't spread out over the rowgroup or in another column file. 

![Row Group](https://github.com/rapid7/armor/blob/master/RowGroup.png)

### Null values

Armor defines that null value information for an entity must be stored after the value length section for an entity in a rowgroup. It doesn't define how nulls should be stored but just states that nulls must follow the value portion. A recommended approach for storing null values is to use bitmaps. If there are many null values that must be recorded you may want to look into compressed bitmaps like [Roaring Bitmp](https://roaringbitmap.org/). Null references within a entity should be relative to its value section, not relative to table overall.

