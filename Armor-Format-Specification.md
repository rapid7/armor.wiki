# Terminology

Before diving into the specification, I'd first like to highlight specific referenced terms in the specification. Please refer to this list and its definition as we go into the specification.

* ColumnFile - A single file that represents column in a table. The file itself is composed of of at least 3 but at most 5 parts which are metdata, entity dictionary, value dictionary, entity index, and row goup.
* Metadata - Store metadata about the column including statistics, when it was compressed if its compressed etc.
* Entity - An atomic unit to write, update, delete data in armor.
* Dictionary - Encodes string values and assign surrogate integers within each file.
* EntityIndex - An index that tracks the the state of entity within the rowgroup. Also contains extra information about its version, instanceId, and whether it still exists.
* RowGroup - The section of armor that stores values for the columns. Think of it as all your row data resides here.
* Roaring Bitmap - A technology used help keep track of null values using a type of compressed bitmap.

# ColumnFile

A column file is composed of 3 to 5 parts. They are 

The first 3 parts of a column file is are merely reserved areas left up to the implementation to define. These are the 




![ColumnFile format](https://github.com/rapid7/armor/blob/master/ColumnFile.png)

# EntityRecord Index

The entity record index is a section of armor that keeps track of the entities within the column file it resides in. It is fixed paged length with 8 distinct parts. The parts are

1. Entity ID

The identifier of the entity. This must be an integer and be unique amongst the the entities on the table (not only within the file). For string based identifiers, they should record the business key and obtain a surrogate key from the entity dictionary section. Within the index there should only be entry per entity.

2. RowGroup offset

This 4 byte value indicates where within the rowgroup the entity's value are for this column. It essentially is like a pointer with the rowgroup of where the the entities data reside.

3. Value Length

The value length describes how many bytes the from the offset within the rowgroup is dedicated to this entities row group data. The max is 4 bytes.

4. Version (Optional)

This defines an entities version number. This section is optional but must be filled in some zero values if a writer decides to not use it. Using the value can be helpful for write situations where order cannot be guaranteed. Having this populated allows the writer to determine whether the income write request for the entity is more recent than what is currently store.

5. Delete

This 1 byte value simply determines whether the entity has been marked for deletion if a writer chooses go with soft deletes. Hard deletes uses cases, the writer should simply delete the record from the index.

6. Null Byte Length

If nulls are allowed on the column then this set of value describes how many bytes from the offset + value length is reserved for null value determination. For example say an entity has 2 null values, depending on the bitmap this may serialize to 2 bytes. Thus if an entity started at offset zero with 10 bytes allocated for values. Then the total amount bytes allocated for this entity within the rowgroup is 12 bytes.

7. Decoded Byte Length

This section only practically only applies for String types but for numeric types it should be equal to the value length for the sake of consistency. Decoded Byte length is the true length of entity after encoding. For example it is expected that all strings values should be encoded. Thus what is stored in the row group offset shouldn't be an array of strings in byte format but rather an array of integers.



![Entity Record Index](https://github.com/rapid7/armor/blob/master/EntityRecordIndex.png)

## RowGroup 

RowGroup section of Armor contains all the actual values for the column as well as possible null values. Basically its a set of values grouped by entity. Each section with the rowgroup belongs to one entity as defined by the EnityRecord's offset, value and null length. It is one contiguous section for an entity and isn't spread out over the rowgroup or in another column file. 

![Row Group](https://github.com/rapid7/armor/blob/master/RowGroup.png)

